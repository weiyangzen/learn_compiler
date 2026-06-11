# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm7150-camcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm7150-camcc.h`
Purpose: SM7150 camera CC binding. It separates exported hardware PLL outputs from clock-register IDs, then enumerates the full camera subsystem clocks plus GDSCs. Study note: that two-tier structure matters because early/even/odd PLL outputs are part of the ABI and not just implementation detail.
