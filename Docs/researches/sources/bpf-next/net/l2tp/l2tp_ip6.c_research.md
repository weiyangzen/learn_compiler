# Research: sources/bpf-next/net/l2tp/l2tp_ip6.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_ip6.c`
- Purpose: IPv6 counterpart to `l2tp_ip.c` for L2TPv3 plain-IP encapsulation.
- Important symbols: `struct l2tp_ip6_net`, `struct l2tp_ip6_sock`, `l2tp_ip6_recv()`, `l2tp_ip6_bind()`/`connect()`, `l2tp_ip6_sendmsg()`, and `l2tp_ip6_push_pending_frames()`.
- Dependencies: IPv6-specific routing, flowlabel/options handling, protocol registration via `inet6_add_protocol()`/`inet6_register_protosw()`, and the same core L2TP helpers as IPv4.
- Integration role: same transport/control role as the IPv4 file, but with IPv6 address validation, scope handling, extension-header send control, and IPv6 error/reporting paths.
- Risks: IPv6 send path is substantially more complex than IPv4 because it handles ancillary data, flow labels, and pending-frame assembly; bind rules around link-local addresses and scope IDs are easy to get wrong; destroy path must flush pending frames before tunnel delete.
- Study notes: compare this file directly with `l2tp_ip.c`; most logic is parallel, but `sendmsg`/bind semantics differ much more than the receive side.
