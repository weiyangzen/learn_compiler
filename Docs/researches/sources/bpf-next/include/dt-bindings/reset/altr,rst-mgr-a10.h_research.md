# Research: sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-a10.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-a10.h`
Purpose: Arria10 reset-manager IDs. Important symbols: grouped by hardware register sections (`MPUMODRST`, `PER0MODRST`, `PER1MODRST`, `BRGMODRST`, `SYSMODRST`, `COLDMODRST`, `NRSTMODRST`, `DBGMODRST`). Dependencies: none. Integration: DTS reset-controller clients use these numeric offsets/bit positions. Risks/study: IDs intentionally jump by register block base (`32`, `64`, `96`, etc.), so they are more like flattened register bit coordinates than dense enums.
