# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm6115-dispcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm6115-dispcc.h`
Purpose: SM6115 display CC binding. It is a small header for MDSS AHB/byte/ESC/MDP/ROT/PCLK/VSYNC and one reset plus one GDSC, suitable for simpler display hardware. Risk: only one reset is exported, so consumers cannot assume subsystem-internal granularity.
