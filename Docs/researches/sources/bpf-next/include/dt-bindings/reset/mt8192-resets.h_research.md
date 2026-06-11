# Research: sources/bpf-next/include/dt-bindings/reset/mt8192-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8192-resets.h`
Purpose: MT8192 reset IDs for `TOPRGU`, a single MMSYS reset, and a few `INFRA` lines. Important symbols include `MT8192_TOPRGU_SW_RST_NUM` plus specific infra thermal/PCIe-related resets. Dependencies/integration: consumed by DTS nodes that reference MT8192 top and infra reset controllers. Risks/study notes: `MT8192_TOPRGU_SW_RST_NUM` is `23` even though the highest named reset is `23`; consumers must know whether the controller treats this as count or max index.
