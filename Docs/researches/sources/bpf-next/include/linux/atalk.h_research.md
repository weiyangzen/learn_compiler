# Research: sources/bpf-next/include/linux/atalk.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/atalk.h`
- Purpose: in-kernel AppleTalk protocol definitions for routing, interfaces, sockets, DDP/AARP headers, timers, globals, and support hooks.
- Important symbols: `struct atalk_route`, `struct atalk_iface`, `struct atalk_sock`, `struct ddpehdr`, `struct elapaarp`, accessors `at_sk()`, `ddp_hdr()`, `aarp_hdr()`, global tables/locks, sysctl/proc init hooks.
- Dependencies/integration: depends on networking core, UAPI AppleTalk types, devices, sk_buffs, and optional proc/sysctl support.
- Risks/study notes: many globals are externally visible, reflecting older network-stack design. Packed AARP layout is ABI-sensitive. Feature presence often depends on compile-time config with stub init/exit helpers.
