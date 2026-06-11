# Research: sources/bpf-next/include/dt-bindings/clock/hi3559av100-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hi3559av100-clock.h`
Large Hi3559AV100 binding split into fixed-rate IDs, peripheral IDs, mux clocks, gate clocks, “complex” composite clocks, PLL clocks, and `HI3559AV100_CRG_NR_CLKS`, plus a second SHUB clock namespace with its own sources and outputs. This is a multi-controller ABI where numeric ranges convey category rather than linear topology; major risks are alias-free but sparse numbering, SHUB/domain confusion, and needing to track special fixed-rate names like `187p5M` or `74p25M`.
