# Research: sources/bpf-next/drivers/clk/microchip/clk-core.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/clk-core.c`
- Purpose/integration: Shared PIC32 clock framework implementing several custom `clk_ops`: peripheral bus clocks (`pic32_pbclk_ops`), reference oscillators (`pic32_roclk_ops`), system PLL (`pic32_spll_ops`), system mux clock with slew handling (`pic32_sclk_ops`/`pic32_sclk_no_div_ops`), and secondary oscillator (`pic32_sosc_ops`). It also provides the `*_register()` helpers used by board/SoC drivers like `clk-pic32mzda.c`.
- Important details/risks: This file manipulates protected MMIO registers with `pic32_syskey_unlock()`, polls readiness/lock bits, and uses the global `pic32_sclk_hw` to block SPLL retuning while it is the active sysclk parent. Study the arithmetic helpers (`roclk_calc_div_trim`, `spll_calc_mult_div`) and the parent-switching code paths carefully; risks are concurrency around `reg_lock`, hardware timeout handling, and operations performed while CPU/system clocks are actively transitioning.
