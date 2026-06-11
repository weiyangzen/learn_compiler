# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm6115-lpasscc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm6115-lpasscc.h`
Purpose: LPASS binding for SM6115. It exports only two SWR-related CGCR indices from separate LPASS and LPASS_AUDIO CC blocks, so it is closer to a register index map than a clock tree. Risk: both namespaces reuse zero, meaning provider context is mandatory.
