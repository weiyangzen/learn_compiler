# Research: sources/bpf-next/net/tipc/netlink.h

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/netlink.h`
- Purpose: shared declarations for the TIPC generic-netlink family, message wrapper, policy arrays, and start/stop functions for both modern and compat interfaces.
- Important symbols: `struct tipc_nl_msg { skb, portid, seq; }`, `extern struct genl_family tipc_genl_family`, and exported policy arrays.
- Dependencies/integration: common header consumed by netlink handlers and the compatibility layer.
- Risks: `tipc_genl_family` is a global ABI anchor; mismatches between declarations here and registrations in `netlink.c`/`netlink_compat.c` would break control-plane behavior.
- Study notes: mostly declarative, but useful when tracing how dump helpers are passed around.
