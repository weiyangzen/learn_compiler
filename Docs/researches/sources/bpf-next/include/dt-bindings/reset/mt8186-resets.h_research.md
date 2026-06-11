# Research: sources/bpf-next/include/dt-bindings/reset/mt8186-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8186-resets.h`
Purpose: MT8186 reset IDs for `TOPRGU`, one MMSYS reset, and a tiny `INFRA` subset. Important symbols are the `MT8186_TOPRGU_*` block and `MT8186_TOPRGU_SW_RST_NUM`, which define the main domain boundary. Dependencies/integration: shared DT ABI for MT8186 reset consumers. Risks/study notes: scope is intentionally partial; absence of more MMSYS/INFRA lines here means other bindings or drivers likely own them, so consumers should not extrapolate IDs.
