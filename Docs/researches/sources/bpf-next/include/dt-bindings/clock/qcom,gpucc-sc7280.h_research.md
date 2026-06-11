# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc7280.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc7280.h`
- SC7280 GPU_CC header with PLL0/1, hub clocks/dividers, GMU/GX clocks, HLOS1 SMMU vote clock, and CX/GX GDSCs.
- It is a mid-generation GPU binding where hub/internal clocks become first-class ABI. Risks are mostly semantic: hub/div vote clocks are easy to misread as direct render clocks.
