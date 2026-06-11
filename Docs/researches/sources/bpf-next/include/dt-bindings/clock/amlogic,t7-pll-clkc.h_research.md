# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,t7-pll-clkc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,t7-pll-clkc.h`
T7 PLL-provider IDs split conceptually by provider groups (`GP0`, `GP1`, `HIFI`, `PCIE`, `MPLL`, `HDMI`, `MCLK`), with numbering restarted inside each group comment section. Integration-wise this suggests per-block/local namespaces rather than one global list; the risk is assuming IDs are globally unique across different T7 PLL providers.
