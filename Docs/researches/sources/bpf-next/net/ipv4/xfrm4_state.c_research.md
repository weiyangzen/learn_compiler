# Research: sources/bpf-next/net/ipv4/xfrm4_state.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/xfrm4_state.c`
- Purpose and role: registers the AF_INET XFRM state operations table.
- Important symbols and dependencies: `xfrm4_state_afinfo` binds `xfrm4_output`, `xfrm4_transport_finish`, and `xfrm4_local_error`; `xfrm4_state_init()` registers it with core XFRM state code.
- Risks and study notes: small file but central glue; actual behavior lives in referenced helpers, so this is mainly useful to map the AF-specific state hook surface.
