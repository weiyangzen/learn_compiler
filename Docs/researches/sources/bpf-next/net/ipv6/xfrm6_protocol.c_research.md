# Research: sources/bpf-next/net/ipv6/xfrm6_protocol.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/xfrm6_protocol.c`
IPv6 XFRM protocol multiplexer for ESP, AH, and IPComp. It maintains per-protocol handler chains and connects them to the IPv6 protocol layer.

Important symbols and configuration:
- `esp6_handlers`, `ah6_handlers`, `ipcomp6_handlers` are RCU-protected handler lists ordered by priority.
- `xfrm6_rcv_encap` dispatches encapsulated inbound packets to protocol-specific input handlers, creating a route if `skb_dst` is missing.
- `xfrm6_protocol_register/deregister` manage handler insertion/removal and dynamically add/remove the corresponding IPv6 protocol handler.
- `xfrm6_input_afinfo` is registered via `xfrm_input_register_afinfo`.

Dependencies and integration role:
- Depends on `inet6_add_protocol`/`inet6_del_protocol`, IPv6 routing for input lookup, and generic XFRM input callbacks.
- This is the central demux layer used by the rest of IPv6 XFRM receive processing.

Risks and study notes:
- Handlers return `-EINVAL` to mean “not mine”; this sentinel drives chain traversal.
- Dynamic protocol registration means handler-list emptiness affects actual protocol presence in the stack.
