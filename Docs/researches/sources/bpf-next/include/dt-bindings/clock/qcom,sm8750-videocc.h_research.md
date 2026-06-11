# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-videocc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-videocc.h`
Purpose: standalone SM8750 video clock-controller binding. Key symbols: AHB/MVS0/MVS0C clock tree, one PLL, sleep/XO clocks, two GDSCs, and reset/areset IDs. Dependencies: none. Integration: full replacement style, unlike SM8650’s incremental header. Risks/study: only `MVS0`/`MVS0C` are present, so consumers should not assume earlier multi-engine naming patterns.
