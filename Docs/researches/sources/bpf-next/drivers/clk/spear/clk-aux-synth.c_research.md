# Research: sources/bpf-next/drivers/clk/spear/clk-aux-synth.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spear/clk-aux-synth.c`
Purpose: implements SPEAr “auxiliary synthesizer” clocks, which derive output rates from `(Fin * X / Y)` with optional extra division by 2 depending on equation select.

Important symbols/configuration: `default_aux_masks` describes register layout; `aux_calc_rate()` interprets rate tables; `clk_aux_recalc_rate()` decodes equation/X/Y from hardware; `clk_register_aux()` registers both the synth clock and an optional gate clock on the same register.

Dependencies: Linux CCF, MMIO accessors, heap allocation, and `clk.h` for rate-table/mask definitions.

Integration role: reusable synthesizer used by SPEAr SoC files for UART, GMAC PHY, I2S, ADC, and similar clocks.

Risks/study notes: rate calculations scale by `10000` to limit overflow and accept up to ~10 KHz error; error handling is mixed because some register failures return `NULL` instead of `ERR_PTR`; optional gate registration shares the same register and spinlock as the synth.
