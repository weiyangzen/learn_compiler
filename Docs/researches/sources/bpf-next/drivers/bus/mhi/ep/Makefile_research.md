# Research: sources/bpf-next/drivers/bus/mhi/ep/Makefile

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/ep/Makefile`
- Purpose: build definition for the MHI endpoint core.
- Important symbols/config: `mhi_ep.o` is composed from `main.o`, `mmio.o`, `ring.o`, `sm.o`.
- Dependencies/integration: all endpoint functionality is built into one module/object when `CONFIG_MHI_BUS_EP` is enabled.
- Study notes: the split maps cleanly to orchestration, MMIO helpers, ring handling, and state machine.
