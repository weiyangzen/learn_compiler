# Research: sources/bpf-next/include/dt-bindings/clock/actions,s500-cmu.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/actions,s500-cmu.h`
Clock ID inventory for the Actions Semi S500 CMU, covering fixed, PLL, system, peripheral, and extra clocks with a final `CLK_NR_CLKS`. It is a DT/provider-consumer ABI table, and the main risk is flat manual numbering: any reorder or mismatch between provider and client drivers breaks clock lookup.
