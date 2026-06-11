# Research: sources/bpf-next/include/dt-bindings/clock/hi3620-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hi3620-clock.h`
Hi3620 clock IDs are explicitly grouped into fixed/factor clocks, muxes, dividers, gates, then a small CIU-clock sub-namespace and `HI3620_NR_CLKS`. Drivers and DTS users rely on those category boundaries, and the separate CIU IDs (`0..3`) are a visible integration wrinkle worth keeping distinct from the main 1..218 space.
