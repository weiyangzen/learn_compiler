# Research: sources/bpf-next/drivers/clk/sprd/pll.h

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/pll.h`
- Purpose: PLL data structures, factor enums, and constructor macros.
- Important symbols/config: `struct reg_cfg`, `struct clk_bit_field`, factor enum from `PLL_LOCK_DONE` through `PLL_POSTDIV`, `struct sprd_pll`, and macro families `SPRD_PLL_WITH_ITABLE_*`, `SPRD_PLL_FW_NAME`, `SPRD_PLL_HW`.
- Dependencies: `common.h`.
- Integration role: lets SoC files declare PLLs by describing register count, ibias thresholds, factor bitfield layout, delay, and FVCO/postdiv behavior.
- Risks: the design assumes all supported PLLs fit the same N/NINT/KINT/IBIAS style model; incorrect factor tables would silently miscompute rates.
- Study notes: `fflag` plus `fvco` encode whether post-divider logic flips above or below a threshold, which matters for SC9860/SC9863A PLL variants.
