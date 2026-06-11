# Research: sources/bpf-next/net/ipv4/tunnel4.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tunnel4.c`
Purpose: IPv4 XFRM tunnel protocol multiplexer for IPv4-in-IPv4, IPv6-in-IPv4, and MPLS-in-IPv4 tunnel handlers.

Important symbols/configuration:
- Handler lists: `tunnel4_handlers`, `tunnel64_handlers`, `tunnelmpls4_handlers`; selected by `fam_handlers()`.
- Registration API: `xfrm4_tunnel_register()`, `xfrm4_tunnel_deregister()`, ordered by handler `priority`.
- Receive paths: `tunnel4_rcv()`, `tunnel64_rcv()`, `tunnelmpls4_rcv()` iterate handlers until one consumes the skb, otherwise send ICMP port-unreachable.
- Error paths: `tunnel4_err()`, `tunnel64_err()`, `tunnelmpls4_err()`.
- Optional XFRM callback bridge: `tunnel4_rcv_cb()` and `tunnel4_input_afinfo` under `CONFIG_INET_XFRM_TUNNEL`.
- Module init/fini register/unregister `net_protocol` handlers with `inet_add_protocol()` / `inet_del_protocol()`.

Dependencies and integration role:
- Depends on XFRM tunnel handler objects (`struct xfrm_tunnel`) and IPv4 protocol dispatch.
- Uses RCU for lockless handler traversal and a mutex for registration mutation.
- Protocol coverage is build-conditional on IPv6/MPLS/XFRM config options.

Risks:
- Registration rejects duplicate priorities per family; ordering is semantic, so conflicts matter.
- Receive handler contract is inversion-prone: a handler returns `0` when it consumed the packet.
- Cleanup relies on `synchronize_net()` after deregistration to flush readers.

Study notes:
- This file is framework code; the actual decapsulation logic lives in registered `xfrm_tunnel` handlers elsewhere.
- The family-specific lists plus priority insertion pattern are the core mechanics to remember.
