# Research: sources/bpf-next/net/phonet/af_phonet.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/af_phonet.c`
Purpose: main `PF_PHONET` family implementation, protocol registration table, wire-header ops, transmit helper paths, receive demux/routing, and module lifecycle.

Important symbols/configuration:
- `proto_tab[]`, `phonet_proto_register()`, `phonet_proto_unregister()` provide per-protocol registration under the family.
- `pn_socket_create()` resolves protocol handlers, including module autoload via `request_module`.
- `phonet_header_ops` defines 1-byte media header create/parse helpers for Phonet devices.
- `pn_send()`, `pn_raw_send()`, `pn_skb_send()` build/send Phonet frames.
- `phonet_rcv()` validates the wire header, delivers broadcast/resource/object-routed traffic locally, or forwards via `phonet_route_output()`.
- `phonet_init()` / `phonet_exit()` register the family, packet type handler, sysctl, and device support.

Dependencies:
- Depends on Phonet socket/device helpers from `net/phonet/*`, packet receive registration (`dev_add_pack`), and Phonet header/message structs from public headers.

Integration role:
- Family-level orchestrator tying together device addressing/routing (`pn_dev.c`), socket lookup (`socket.c`), datagram (`datagram.c`), and pipe endpoint (`pep.c`) protocols.

Risks:
- Routing vs local-delivery logic depends on current device/address tables; races are explicitly acknowledged in comments.
- `phonet_rcv()` both consumes and forwards packets, so skb shape/headroom assumptions are important.

Study notes:
- Read this after `pn_dev.c` and `socket.c`; it makes more sense once address lookup and socket hashing are understood.
