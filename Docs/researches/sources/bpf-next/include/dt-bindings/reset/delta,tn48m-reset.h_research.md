# Research: sources/bpf-next/include/dt-bindings/reset/delta,tn48m-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/delta,tn48m-reset.h`
Purpose: Delta TN48M CPLD-exposed reset IDs. Important symbols: resets for two CPUs, switch MAC, two PHYs, and PoE. Dependencies: none. Integration: DTS can control platform-level board resets via the CPLD GPIO/reset driver. Risks/study: this is board-specific, not SoC-wide.
