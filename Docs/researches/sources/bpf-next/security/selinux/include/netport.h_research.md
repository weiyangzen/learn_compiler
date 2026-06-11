# Research: sources/bpf-next/security/selinux/include/netport.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/netport.h`
- Purpose: interface for protocol/port-to-SID lookup/cache.
- Important symbols: `sel_netport_flush()`, `sel_netport_sid()`.
- Dependencies: basic integer types.
- Integration role: used for `name_bind`/`name_connect` checks in socket paths.
- Risks: behavior for ephemeral vs privileged ports is decided by callers, not this API.
- Study notes: see `selinux_socket_bind()` and `selinux_socket_connect_helper()` for the policy points that consume it.
