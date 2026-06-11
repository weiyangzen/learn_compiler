# Research: sources/bpf-next/drivers/clk/berlin/berlin2-pll.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/berlin2-pll.c`
- Purpose: simple Berlin2 PLL read-only rate calculator and registrar.
- Important symbols/configuration: `struct berlin2_pll`, register constants `SPLL_CTRL*`, formula in `berlin2_pll_recalc_rate()` using `fbdiv`, `rfdiv`, `vcodivsel`, and `map->mult`, and `berlin2_pll_register()`.
- Dependencies: `berlin2-pll.h`, MMIO, CCF, 64-bit division helpers.
- Integration role: shared PLL primitive used by `bg2.c` and `bg2q.c` for SYSPLL/MEMPLL/CPUPLL-style clocks.
- Risks: division tables come from `berlin2_pll_map`; bad `rfdiv`/`vcodiv` values are clamped only with warnings and fallback `1`, which avoids faults but can hide hardware/config problems.
- Study notes: very small file; the key is the map-driven divisor lookup rather than any dynamic control.
