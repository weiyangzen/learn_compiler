# Research: sources/bpf-next/include/dt-bindings/regulator/mediatek,mt6360-regulator.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/mediatek,mt6360-regulator.h`
Purpose: MT6360 BUCK/LDO operating-mode constants. Important symbols: `MT6360_OPMODE_NORMAL`, `LP`, `ULP`. Dependencies: none. Integration: DTS regulator mode properties use these values. Risks/study: normal mode is encoded as `0`, so zero-initialized defaults can matter.
