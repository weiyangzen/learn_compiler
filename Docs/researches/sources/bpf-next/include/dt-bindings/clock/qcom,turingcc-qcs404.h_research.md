# Research: sources/bpf-next/include/dt-bindings/clock/qcom,turingcc-qcs404.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,turingcc-qcs404.h`
Purpose: small binding for the QCS404 Turing/Q6 wrapper clocks. Key symbols: five Q6SS/wrapper AHB/AON clock IDs. Dependencies: none. Integration: DSP-related DT nodes can reference these clocks without encoding raw integers. Risks/study: no resets or power domains; sparse scope suggests this is an auxiliary controller, not a full clock tree.
