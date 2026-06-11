# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkmp.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkmp.c`
Purpose: ops for `parent * N * K >> P / M` clocks, typical for CPU PLLs and related blocks. Important symbols/config: `ccu_nkmp_calc_rate()`, exhaustive best-rate search over power-of-two `P`, `max_rate` clamp, and careful mask generation that avoids `GENMASK()` on zero-width fields. Dependencies/integration: used by several SoC PLL descriptors including ones with partially unused fields. Risks/study notes: this code explicitly guards zero-width bitfields, which is important because some macro-generated clocks may omit `K`, `M`, or `P`.
