# Research: sources/bpf-next/drivers/media/i2c/ccs-pll.h

Source group: `group-002131-43e722e4cbea`
Grouped report: `Docs/researches/groups/group-002131-43e722e4cbea_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs-pll.h`
- Purpose: public definitions for the generic CCS PLL solver.
- Important symbols: bus-type and `CCS_PLL_FLAG_*` constants; `struct ccs_pll_branch_fr`/`_bk` for front/back clock-tree state; `struct ccs_pll` for full input/output configuration; `struct ccs_pll_limits` for sensor limits; `ccs_pll_calculate()` API.
- Dependencies/integration: shared by the generic CCS driver and any other sensor code that wants the helper; all solver behavior in `ccs-pll.c` is parameterized through these structs.
- Study notes: the header cleanly separates sensor limits from board/system inputs, making it useful as a standalone clock-planning abstraction for CSI-2 D-PHY and C-PHY devices.
