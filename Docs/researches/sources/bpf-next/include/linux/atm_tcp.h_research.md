# Research: sources/bpf-next/include/linux/atm_tcp.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/atm_tcp.h`
- Purpose: driver-specific operations contract for the ATM-over-TCP driver.
- Important symbols: `struct atm_tcp_ops` with attach/create/remove callbacks and `owner`; exported global `atm_tcp_ops`.
- Dependencies/integration: connects ATM core/VCC handling to the ATMTCP transport module.
- Risks/study notes: module ownership matters because callbacks cross subsystem boundaries.
