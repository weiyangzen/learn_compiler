# Research: sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sm8150.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sm8150.h`
Purpose: SM8150 video clock binding. Key symbols: `IRIS`, `MVS0`, `MVS1`, `MVSC`, one PLL, five resets, and three GDSCs. Dependencies: none. Integration: bridge generation between Venus-style and later richer MVS clock trees. Risks/study: sparse clock list means driver-side derived clocks likely exist elsewhere; only visible ABI should be used.
