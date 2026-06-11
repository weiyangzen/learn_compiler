# Research: sources/bpf-next/include/dt-bindings/reset/rockchip,rk3506-cru.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3506-cru.h`
Purpose: RK3506 CRU reset ID table flattened from many `SOFTRST_CONxx` registers. Important symbols are `SRST_*` entries grouped by comment blocks that annotate the source reset register. Dependencies/integration: DT consumers use these IDs with the RK3506 CRU reset provider; the comments preserve register provenance for driver tables and manual tracing. Risks/study notes: flattened numbering hides hardware register boundaries, so the `SOFTRST_CON` comments are important study aids when correlating with manuals.
