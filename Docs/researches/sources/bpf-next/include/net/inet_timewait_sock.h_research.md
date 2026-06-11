# Research: sources/bpf-next/include/net/inet_timewait_sock.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_timewait_sock.h`
- Purpose: compact TIME_WAIT socket representation and lifecycle API.
- Important symbols: `struct inet_timewait_sock`, bind/unhash/schedule/purge helpers, and network accessor helpers.
- Dependencies/integration: reuses `sock_common` layout, bind bucket pointers, death-row scheduling, timers, and optional PSP / xmit validation hooks.
- Risks/study notes: this is explicitly a memory-optimized substitute for full sockets; many fields mirror `inet_sock`/`sock_common`, so consistency with lookup code is critical.
