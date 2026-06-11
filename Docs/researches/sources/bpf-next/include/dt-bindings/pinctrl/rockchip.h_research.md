# Research: sources/bpf-next/include/dt-bindings/pinctrl/rockchip.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/rockchip.h`
Purpose: Rockchip generic pinctrl constants for bank-local pin numbers. Important symbols: `RK_PA0`..`RK_PD7` and `RK_FUNC_GPIO`. Dependencies: none. Integration: Rockchip DTS pin groups use these symbolic offsets and function selectors. Risks/study: this header only defines per-bank offsets, not full global pin IDs; meaning comes from the surrounding bank/function tuple.
