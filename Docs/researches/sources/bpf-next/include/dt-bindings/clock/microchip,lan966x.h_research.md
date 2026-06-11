# Research: sources/bpf-next/include/dt-bindings/clock/microchip,lan966x.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/microchip,lan966x.h`
Purpose: LAN966x clock ID definitions for generated clocks and a few gate-only clocks. Important symbols are `GCK_ID_*`, `GCK_GATE_*`, and the aggregate `N_CLOCKS`.
Dependencies/integration: likely used by a single LAN966x clock provider where IDs 0-13 are programmable/generated outputs and 14-17 are simple gates. Risks/study notes: the mixed prefixing (`GCK_ID_` vs `GCK_GATE_`) signals two clock classes sharing one numbering space.
