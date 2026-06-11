# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sc8280xp-lpasscc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sc8280xp-lpasscc.h`
Purpose: tiny LPASS-related binding for SC8280XP, exporting a few SWR CGCR indices from LPASS AUDIO CC CSR and LPASS TCSR. It is effectively a register-selector ABI rather than a broad clock tree. Risk: both sections start at zero because they refer to different register blocks/providers.
