# Research: sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sm8250.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sm8250.h`
Purpose: SM8250 video clock/reset/GDSC binding. Key symbols: `MVS0/MVS1` source/divider clocks, `MVS0C/MVS1C`, two PLLs, seven reset IDs, and four GDSCs. Dependencies: none. Integration: more explicit divider/source modeling than SM8150. Risks/study: reset names are CVP-prefixed while clocks are generic MVS names, so subsystem ownership should be checked carefully.
