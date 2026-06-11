# Research: sources/bpf-next/include/dt-bindings/clock/microchip,sparx5.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/microchip,sparx5.h`
Purpose: very small SPARX5 clock ID set for core, DDR, CPU/ARM auxiliary clocks, and SyncE. Important symbols are `CLK_ID_CORE` through `CLK_ID_SYNCE`, plus `N_CLOCKS`.
Dependencies/integration: likely one clock provider with a tiny fixed clock array. Risks/study notes: no per-block scoping exists, so these IDs are only meaningful for the SPARX5 provider.
