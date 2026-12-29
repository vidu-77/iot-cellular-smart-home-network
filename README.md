# IoT Smart Home Network: ISP, Cable Modem and 3G/4G Clients

A Cisco Packet Tracer project that shows how to monitor and control smart home devices from anywhere. A smartphone on the cellular network reaches an IoT server at the ISP, and that server talks to the devices at home.

![Network topology](Iot_Cellular.png)

## Features

- ISP router with two DHCP pools (cellular and WAN)
- Cellular access through a cell tower and Central Office Server
- Cable internet access through Cloud-PT and a cable modem
- Home gateway with Wi-Fi, DHCP and private addressing
- Central IoT server, reachable by name at `www.ioe.org`

## Network Areas

| Area | Devices |
|---|---|
| ISP / Internet | 2911 router, Cloud-PT, Central Office Server |
| ISP Servers | 2960 switch, DNS server, IoT server |
| Home | Cable modem, DLC100 home gateway, laptop, IoT devices |
| Street | Smartphone, cell tower |

## IoT Devices

| Name | Device | Connection to gateway |
|---|---|---|
| IoT0 | Light | Wireless |
| IoT1 | Siren | Ethernet |
| IoT2 | Smoke detector | Ethernet |
| IoT3 | Motion detector | Ethernet |
| IoT4 | Humidifier | Wireless |
| IoT5 | Humidity monitor | Wireless |

## Main Connections

| From | To |
|---|---|
| Router G0/0 | Switch G0/1 |
| Router G0/1 | Cloud-PT Eth6 |
| Router G0/2 | Central Office Server (FastEthernet) |
| Switch Fa0/1 | DNS server |
| Switch Fa0/2 | IoT server |
| Cloud-PT Coax7 | Cable modem |
| Cable modem | Home gateway (Internet port) |
| Central Office Server Coax0/0 | Cell tower |
| Cell tower | Smartphone (3G/4G) |

## IP Addressing

### Subnets

| Network | Purpose | Gateway |
|---|---|---|
| `10.0.0.0/24` | ISP servers | `10.0.0.1` |
| `209.165.200.224/27` | WAN (cable customers) | `209.165.200.225` |
| `209.165.201.224/27` | Cellular | `209.165.201.225` |
| `192.168.25.0/24` | Home LAN (private) | `192.168.25.1` |

### Devices

| Device | Interface | IP address | Assigned by |
|---|---|---|---|
| ISP router | G0/0 | `10.0.0.1/24` | Static |
| ISP router | G0/1 | `209.165.200.225/27` | Static |
| ISP router | G0/2 | `209.165.201.225/27` | Static |
| DNS server | Fa0 | `10.0.0.254/24` | Static |
| IoT server | Fa0 | `10.0.0.253/24` | Static |
| Home gateway | Internet (WAN) | `209.165.200.230/27` | ISP DHCP |
| Home gateway | LAN | `192.168.25.1/24` | Static |
| Laptop | Wireless | `192.168.25.105/24` (example) | Gateway DHCP |
| IoT devices | Ethernet / Wireless | `192.168.25.x/24`, e.g. `.106` | Gateway DHCP |
| Central Office Server | FastEthernet | `209.165.201.x/27` | ISP DHCP |
| Smartphone | 3G/4G | `209.165.201.x/27` | ISP DHCP |

The cable modem, switch, Cloud-PT and cell tower need no IP address in this design. They only pass traffic through.

## How It Works

### 1. Devices get addresses

- The ISP router gives public addresses to the home gateway and the cellular side.
- The home gateway gives private addresses to the laptop and IoT devices.

### 2. Home devices connect to the IoT server

```mermaid
flowchart LR
    A[IoT device<br>192.168.25.x] --> B[Home gateway<br>NAT to 209.165.200.230]
    B --> C[Cable modem and Cloud]
    C --> D[ISP router]
    D --> E[IoT server<br>10.0.0.253]
```

The gateway uses NAT, so all home traffic leaves with its WAN address, `209.165.200.230`.

### 3. The phone controls the home

```mermaid
sequenceDiagram
    participant P as Smartphone
    participant D as DNS 10.0.0.254
    participant S as IoT server 10.0.0.253
    participant H as Home device
    H->>S: Register and stay connected
    P->>D: Where is www.ioe.org?
    D-->>P: 10.0.0.253
    P->>S: Log in and send a command
    S->>H: Forward the command
    H-->>S: Report new status
    S-->>P: Show new status
```

The phone never talks to a home device directly. The IoT server sits in the middle.

### Routing

All three ISP networks are directly connected to the router. No static routes or routing protocol are needed.

## Configuration

### ISP router

```
enable
configure terminal

interface g0/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 209.165.200.225 255.255.255.224
 no shutdown
interface g0/2
 ip address 209.165.201.225 255.255.255.224
 no shutdown
exit

ip dhcp excluded-address 209.165.201.225 209.165.201.229
ip dhcp pool CELL
 network 209.165.201.224 255.255.255.224
 default-router 209.165.201.225
 dns-server 10.0.0.254
exit

ip dhcp excluded-address 209.165.200.225 209.165.200.229
ip dhcp pool WAN
 network 209.165.200.224 255.255.255.224
 default-router 209.165.200.225
 dns-server 10.0.0.254
end
write memory
```

### Servers

| Setting | DNS server | IoT server |
|---|---|---|
| IP address | `10.0.0.254` | `10.0.0.253` |
| Subnet mask | `255.255.255.0` | `255.255.255.0` |
| Default gateway | `10.0.0.1` | `10.0.0.1` |
| Service | DNS on: `www.ioe.org` → `10.0.0.253` | IoT registration on |

### Home gateway

| Setting | Value |
|---|---|
| Internet connection | DHCP |
| LAN IP | `192.168.25.1/24` |
| Wireless | Set an SSID and passphrase |

Laptop and IoT devices use DHCP. Wireless devices must use the same SSID and passphrase as the gateway.

## How to Run

1. Install Cisco Packet Tracer.
2. Download `Iot_Cellular.pkt` from this repository.
3. Open it and wait for the links and DHCP to come up.
4. On the smartphone, open **Desktop → Web Browser**.
5. Go to `www.ioe.org` and log in with the IoT server account.
6. Turn a device on or off and check it in the Home area.

## Testing

| Test | Run from | Expected result |
|---|---|---|
| `ipconfig` | Laptop | `192.168.25.x` address |
| `ping 10.0.0.253` | Laptop, smartphone | Replies |
| `ping www.ioe.org` | Laptop, smartphone | Resolves to `10.0.0.253` |
| `show ip dhcp binding` | ISP router | Leases for gateway and cellular side |
| `show ip interface brief` | ISP router | G0/0, G0/1, G0/2 are up |

## Troubleshooting

| Problem | Check |
|---|---|
| `169.254.x.x` address | DHCP failed. Check links, pool and Wi-Fi settings |
| IP ping works, name fails | DNS service and the `www.ioe.org` record |
| Device missing from the IoT page | Server address and login on the device |
| Phone has no address | Cell tower link and the `CELL` pool |

## Skills Practised

DHCP, DNS, NAT, subnetting, cable and cellular access, and IoT device registration.