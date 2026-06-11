# Research: sources/bpf-next/drivers/clk/at91/clk-audio-pll.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-audio-pll.c`
Purpose: Implements the SAMA5D2 audio PLL family as three separate clocks: fractional source (`frac`), PMC divider output, and PAD divider output. Important symbols are the register-field macros, `clk_audio_frac/pad/pmc` structs, rate formulas in `clk_audio_pll_fout()` and the `*_determine_rate()`/`*_set_rate()` paths, plus the exported registration functions. Dependencies are the common clock framework, `regmap`, PMC audio PLL register definitions from `linux/clk/at91_pmc.h`, and callers in DT glue or SoC setup. Integration role is to expose audio-capable parent-changeable clocks so generated clocks like I2S/ClassD can request audio-friendly rates. Risks/study notes: PAD/PMC set-rate code assumes determine-rate already shaped requests into reachable integer divisors, and the search loops are brute-force but bounded.
