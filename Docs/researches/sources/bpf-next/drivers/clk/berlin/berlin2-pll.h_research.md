# Research: sources/bpf-next/drivers/clk/berlin/berlin2-pll.h

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/berlin2-pll.h`
- Purpose: public map schema and registration prototype for Berlin2 PLLs.
- Important symbols/configuration: `struct berlin2_pll_map` (`vcodiv[16]`, `mult`, field shifts) and `berlin2_pll_register()`.
- Dependencies: none beyond basic kernel types from includers.
- Integration role: descriptor contract between SoC-specific PLL tables and `berlin2-pll.c`.
- Risks: the `vcodiv` table is trusted verbatim; zeros have special warning/fallback behavior in the implementation.
- Study notes: read alongside the rate formula in `berlin2-pll.c`; each map encodes a specific SoC register layout and divider decode.
