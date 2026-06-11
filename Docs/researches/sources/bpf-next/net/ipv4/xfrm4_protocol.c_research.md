# Research: sources/bpf-next/net/ipv4/xfrm4_protocol.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/xfrm4_protocol.c`
- Purpose and role: multiplexer/registry for IPv4 XFRM transport protocols (`ESP`, `AH`, `IPComp`), dispatching packet handlers, ICMP error callbacks, and encapsulated input to registered protocol handlers.
- Important symbols and dependencies: handler lists `esp4_handlers`/`ah4_handlers`/`ipcomp4_handlers`, `xfrm4_rcv_encap()`, per-protocol receive/error functions, `xfrm4_protocol_register()/deregister()`, protocol registration via `inet_add_protocol()/inet_del_protocol()`, and `xfrm_input_register_afinfo()`.
- Risks and study notes: handlers are priority-ordered linked lists under RCU, with mutation serialized by `xfrm4_protocol_mutex`; deregistration waits with `synchronize_net()`, so lifetime assumptions matter; good study path is how encapsulated UDP/ESP from `xfrm4_input.c` lands here.
