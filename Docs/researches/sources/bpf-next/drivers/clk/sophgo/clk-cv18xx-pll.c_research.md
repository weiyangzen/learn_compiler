# Research: sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-pll.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-pll.c`
Purpose: CV18xx PLL algorithms for integral and fractional PLLs.

Important symbols/configuration: `cv1800_clk_ipll_ops` and `cv1800_clk_fpll_ops`; `ipll_calc_rate()` / `ipll_find_rate()` search valid pre/div/post combinations; `pll_get_mode_ctrl()` chooses `mode` and `ictrl` satisfying hardware inequalities; fractional mode uses synthesizer state (`pll_syn->en`, `clk_half`, `set`) and binary-search-like tuning in `fpll_find_synthesizer()`.

Dependencies/integration: relies on limits/macros from `clk-cv18xx-pll.h` and shared bit helpers from `clk-cv18xx-common.h`; backs the PLL objects declared in `clk-cv1800.c`.

Risks: search loops can be expensive but bounded by small ranges; some setters ignore helper return codes and proceed; lock-wait failure only warns; behavior differs materially depending on synthesizer enable bit.

Study notes: two separate models exist here: plain integer PLL and synthesizer-assisted fractional PLL. Keep them distinct while tracing rate changes.
