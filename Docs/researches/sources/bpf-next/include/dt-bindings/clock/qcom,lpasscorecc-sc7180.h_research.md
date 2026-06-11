# Research: sources/bpf-next/include/dt-bindings/clock/qcom,lpasscorecc-sc7180.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpasscorecc-sc7180.h`
- SC7180 LPASS core CC binding for the digital PLL, external MCLK, primary/secondary LPAIF clocks, and SysNoC mport core clock, plus separate LPASS core and audio power-domain namespaces.
- This file is compact but multi-namespace. Study note: both power-domain groups start at zero because they describe different providers/classes, not a shared index space.
