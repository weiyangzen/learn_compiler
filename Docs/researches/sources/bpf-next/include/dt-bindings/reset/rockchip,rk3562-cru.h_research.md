# Research: sources/bpf-next/include/dt-bindings/reset/rockchip,rk3562-cru.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/rockchip,rk3562-cru.h`
Purpose: RK3562 reset binding flattened from several clock/reset units (`CRU`, `PMU0`, `PMU1`, DDR, sub-DDR, PERI). Important symbols are grouped with comments naming source reset registers and offsets, plus a notably out-of-sequence `SRST_P_DDR_PHY 290`. Dependencies/integration: used by the RK3562 reset driver to expose one namespace across multiple internal reset blocks. Risks/study notes: the non-monotonic placement of `290` inside the DDR section stands out and may mirror a fixed ABI decision; do not renumber for local neatness.
