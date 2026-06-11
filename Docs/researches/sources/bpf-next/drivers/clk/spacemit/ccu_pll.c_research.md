# Research: sources/bpf-next/drivers/clk/spacemit/ccu_pll.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_pll.c`
Purpose: implementation of SpacemiT PLL and PLLA clock operations, including enable/disable, rate selection from tables, initialization, and lock polling.

Important symbols/configuration: `ccu_pll_lookup_best_rate()` chooses the nearest table entry by absolute delta; regular PLLs use enable bit `BIT(31)` in `SWCR3`, while PLLA uses `BIT(16)` in `SWCR2`; `ccu_pll_init()`/`ccu_plla_init()` detect whether current register contents match a known table and otherwise disable and seed the first table entry; `spacemit_ccu_{pll,plla}_ops` export the two variants.

Dependencies: Linux CCF, math helpers, `regmap`, and table/config types from `ccu_pll.h`.

Integration role: core runtime for K1/K3 root PLLs. The SoC files contribute only rate tables and register offsets; this file handles actual policy and hardware sequencing.

Risks/study notes: rate changes are table-only, not formula-derived; if hardware boots with unknown PLL register contents, init rewrites them to entry 0; `recalc_rate()` warns and returns 0 on unmatched hardware state; enable paths rely on `lock_regmap` having been set correctly by probe.
