# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-gpucc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-gpucc.h`
Purpose: SM8750 GPU_CC binding. Key symbols: AHB/CB/CX/GX/hub/pll/sleep clocks, one `GPU_CC_CX_GDSC`, and seven reset IDs. Dependencies: none. Integration: adds reset ABI absent from SM8650 GPU header and exposes more hub/AHB FF detail. Risks/study: only one power-domain ID is exported here, so GX power handling likely moved or is implicit elsewhere.
