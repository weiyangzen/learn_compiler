# Research: sources/bpf-next/drivers/clk/sprd/pll.c

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/pll.c`
- Purpose: programmable PLL implementation for Spreadtrum clocks, including multi-register factor extraction, rate calculation, and rate programming.
- Important symbols/config: factor access macros (`pindex`, `pshift`, `pmask`, `pinternal_*`); low-level IO helpers `sprd_pll_read()`/`sprd_pll_write()`; rate helpers `pll_get_refin()`, `pll_get_ibias()`, `_sprd_pll_recalc_rate()`, `_sprd_pll_set_rate()`; exported `sprd_pll_ops`.
- Dependencies: regmap, delay helpers, memory allocation, and generic clock math helpers like `DIV_ROUND_CLOSEST_ULL`.
- Integration role: all SoC PLL descriptors in the SC9860/SC9863A files rely on this code to interpret per-PLL bitfield tables and expose dynamic rate changes through the CCF.
- Risks: `sprd_pll_determine_rate()` is effectively a stub returning `0`; most regmap failures are ignored or only weakly checked; the setter performs complex arithmetic with hardware-specific assumptions about `refin`, `fvco`, and sigma-delta fields; parent rate argument is largely informational.
- Study notes: the bitfield table is flattened across `regs_num` 32-bit registers by using absolute bit positions, which is the key trick that makes one generic PLL engine support many hardware layouts.
