# Research: sources/bpf-next/drivers/clk/spear/spear6xx_clock.c

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/spear/spear6xx_clock.c`
- Purpose: SPEAr6xx clock-tree registration, structurally similar to SPEAr3xx but with a smaller family-specific surface and a different peripheral map.
- Important symbols/config: register macros over `misc_base`; tables `pll_rtbl`, `aux_rtbl`, `gpt_rtbl`; parent arrays for `clcd`, `uart`, `firda`, `gpt*`, and `ddr`; single entrypoint `spear6xx_clk_init`.
- Dependencies: same SPEAr-specific clock helper layer as SPEAr3xx plus generic CCF registration functions and `clkdev` aliasing.
- Integration role: builds oscillator, PLL/VCO, bus, UART/FIRDA/CLCD/GPT, USB, AHB/APB, and peripheral gates so platform drivers can resolve clocks by name.
- Risks: visible naming inconsistency where `pll3_clk` is registered with parent `"osc_24m_clk"` even though this file creates `"osc_30m_clk"`; `GPT1_CLK_ENB` and `GPT2_CLK_ENB` both map to bit `11`; no systematic error handling for failed registrations or reg operations.
- Study notes: unlike SPEAr3xx there is no `ras_*` subtree here; shared GPT0/1 synthetic clock and split GPT2/GPT3 synths are the key timer-specific shape.
