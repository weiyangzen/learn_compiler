# Research: sources/bpf-next/drivers/clk/spear/clk-gpt-synth.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spear/clk-gpt-synth.c`
Purpose: synthesizer for general-purpose timer clocks with rate formula `Fin / ((2^(N+1)) * (M+1))`.

Important symbols/configuration: `GPT_MSCALE_MASK` and `GPT_NSCALE_*` decode the divider register; `gpt_calc_rate()` uses rate-table entries; `clk_gpt_recalc_rate()` reconstructs the composite divisor; `clk_register_gpt()` performs standard single-parent clock registration.

Dependencies: Linux CCF/MMIO and SPEAr `clk.h`.

Integration role: reusable helper for GPT-related programmable clocks in SPEAr platforms.

Risks/study notes: implementation assumes register encoding exactly matches the documented split M/N layout; failures again collapse to `NULL` after logging; arithmetic is straightforward integer division, so rounding is toward zero.
