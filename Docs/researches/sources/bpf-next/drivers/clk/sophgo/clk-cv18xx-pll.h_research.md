# Research: sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-pll.h

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-pll.h`
Purpose: PLL descriptor types, register-field macros, and constructor macros for CV18xx PLL objects.

Important symbols/configuration: `struct cv1800_clk_pll_limit`, `struct cv1800_clk_pll_synthesizer`, packed field masks for pre/post div, mode, div, and ictrl, plus `CV1800_INTEGRAL_PLL` / `CV1800_FACTIONAL_PLL`.

Dependencies/integration: used by `clk-cv18xx-pll.c` and `clk-cv1800.c`.

Risks: the header encodes raw register layout; `FACTIONAL` is misspelled in macro names but used consistently.

Study notes: this file defines the PLL register grammar that the algorithm file manipulates.
