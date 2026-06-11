# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc7180.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc7180.h`
- Small SC7180 GPU_CC binding exposing PLL1, AHB/CRC/GMU/CXO/GMU source clocks and CX/GX power domains.
- There are no reset indices here, so consumers only get clock and GDSC IDs. Study note: this is an intentionally minimal GPU provider compared with later SoCs.
