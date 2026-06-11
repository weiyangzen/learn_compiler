# Research: sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1-divider.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1-divider.c`
- Purpose: custom ADC divider clock for MA35D1, modeling a register where stored value is `(divider - 1)` and effective divisors are doubled.
- Important symbols: `struct ma35d1_adc_clk_div`, `ma35d1_clkdiv_*` ops, exported `ma35d1_reg_adc_clkdiv()`.
- Dependencies: generic divider helpers (`divider_recalc_rate`, `divider_determine_rate`, `divider_get_val`), devm allocation/registration, shared spinlock from caller.
- Integration role: used by the top-level MA35D1 driver for `adc_div`, where ordinary divider helpers are insufficient.
- Risks: `mask_bit` handling writes `data |= dclk->mask`, so constructor argument can force unrelated bits on every rate change; generated table makes actual divisor `2 * val`, which is subtle and easy to misuse.
- Study notes: table is synthesized at runtime from width, not static; stored register values are offset by one both on read and write.
