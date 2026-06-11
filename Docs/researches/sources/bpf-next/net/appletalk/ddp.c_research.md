# Research: sources/bpf-next/net/appletalk/ddp.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/appletalk/ddp.c`
Purpose: main AppleTalk DDP protocol stack implementation: sockets, interface/routing tables, packet receive/transmit, ioctl management, module init/teardown.

Important symbols/configuration:
- Global protocol state:
  - socket hash/list: `atalk_sockets`, `atalk_sockets_lock`
  - routing list: `atalk_routes`, `atalk_routes_lock`
  - interface list: `atalk_interfaces`, `atalk_interfaces_lock`
  - default route: `atrtr_default`
- Socket lifecycle: `atalk_create`, `atalk_bind`, `atalk_connect`, `atalk_sendmsg`, `atalk_recvmsg`, `atalk_release`.
- Routing/interface management: `atrtr_create/delete/find`, `atif_add_device/drop_device/probe_device`, `atif_ioctl`, `atrtr_ioctl`.
- RX paths: `atalk_rcv` for DDP/SNAP and `ltalk_rcv` for LocalTalk short-header expansion.
- TX path: `atalk_sendmsg` builds DDP header, resolves route, computes checksum, and sends via `aarp_send_ddp` / direct loopback.
- Registered protocol family: `PF_APPLETALK`; socket ops in `atalk_dgram_ops`.

Dependencies/integration:
- Depends on `aarp.c` for address resolution/probing and on proc/sysctl optional helpers.
- Registers SNAP client for DDP and packet handlers for LocalTalk / PPPTalk.
- Uses generic socket, notifier, routing, and skb helpers from the networking core.

Risks:
- Many global mutable lists protected by rwlocks; lock-order comment notes `atalk_routes_lock --> iface_lock`.
- Routing and device teardown must coordinate with sockets and queued skbs; bugs would likely be use-after-free or stale route/interface references.
- Probe/address assignment logic modifies interface status flags in place and relies on AARP asynchronous responses.
- Several legacy behaviors are intentionally permissive, e.g. broadcast connect warning instead of hard failure.
- Namespace support is effectively absent beyond rejecting non-`init_net`.

Study notes:
- This is the core AppleTalk file; read in layers:
  1. socket table and lifetime
  2. interface/route tables
  3. RX/TX packet paths
  4. ioctl/control plane
- `atalk_rcv` + `atalk_route_packet` show how local delivery vs forwarding is decided.
