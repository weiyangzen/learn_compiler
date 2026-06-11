# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nk.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nk.c`
Purpose: ops for clocks of the form `parent * N * K`, with optional gate and fixed post-divider. Important symbols/config: exhaustive `ccu_nk_find_best()`, recalculation using offsets/defaults, and `ccu_helper_wait_for_lock()` after programming. Dependencies/integration: used for periph-style PLLs that multiply by two factors. Risks/study notes: search only accepts rates at or below target; post-divider compensation is handled outside the raw register math.
