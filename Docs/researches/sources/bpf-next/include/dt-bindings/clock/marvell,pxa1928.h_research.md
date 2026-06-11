# Research: sources/bpf-next/include/dt-bindings/clock/marvell,pxa1928.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/marvell,pxa1928.h`
PXA1928 defines clock IDs as `control register offset/4`, explicitly documented in the comment, for APB and AXI peripherals. That makes the ABI layout-derived rather than dense/sequential; it is robust for register mapping but risky if any code assumes small contiguous indices.
