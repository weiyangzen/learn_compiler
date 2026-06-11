# Research: sources/bpf-next/include/dt-bindings/memory/mt8192-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt8192-larb-port.h`
Purpose: MT8192 M4U port definitions with documented DMA region policy, null larbs, and many repeated IMG/CAM block layouts. It uses `MTK_M4U_ID(...)` from [`mtk-memory-port.h`](#). Risks/study notes: repeated block shapes across larbs are convenient for pattern-matching but also raise copy/paste risk, especially around reserve/fake nodes and CCU ports.
