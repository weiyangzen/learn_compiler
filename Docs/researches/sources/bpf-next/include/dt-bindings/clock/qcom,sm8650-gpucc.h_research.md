# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-gpucc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-gpucc.h`
Purpose: SM8650 GPU clock-controller binding. Key symbols: CX/GX clock IDs, GMU/GFX3D/hub/pll/sleep clocks, and two GDSC IDs. Dependencies: none. Integration: GPU DT nodes and GPU_CC driver share these indices. Risks/study: no reset IDs here, only clocks and power domains; compare CX/GX split against later SM8750/X1E layouts.
