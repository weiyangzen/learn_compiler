# Research: sources/bpf-next/include/dt-bindings/reset/qcom,sm8450-gpucc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,sm8450-gpucc.h`
Purpose: GPUCC reset bindings for SM8450. Important symbols cover ACD, CX, fast hub, FF, GFX3D AON, GMU, GX, XO, and GX ACD iroot. Dependencies/integration: used by the SM8450 GPU reset controller. Risks/study notes: CX/GX/AON distinctions map to different GPU power/clock domains; using the wrong line could reset only infrastructure or only the graphics core.
