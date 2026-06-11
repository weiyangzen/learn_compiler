# Research: sources/bpf-next/net/ipv6/xfrm6_state.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/xfrm6_state.c`
Minimal AF_INET6 XFRM state registration file. It binds the IPv6 family to the output, transport-finish, and local-error helpers defined elsewhere.

Important symbols and configuration:
- `xfrm6_state_afinfo` sets `.family = AF_INET6`, `.proto = IPPROTO_IPV6`, `.output = xfrm6_output`, `.transport_finish = xfrm6_transport_finish`, `.local_error = xfrm6_local_error`.
- `xfrm6_state_init/fini` register and unregister the AF info.

Dependencies and integration role:
- Pure glue to generic XFRM state registration; depends on implementations in `xfrm6_output.c` and `xfrm6_input.c`.
- This file is the family binding point rather than a logic-heavy implementation file.

Risks and study notes:
- Small but important: if state registration fails, most of the rest of IPv6 XFRM plumbing cannot engage.
