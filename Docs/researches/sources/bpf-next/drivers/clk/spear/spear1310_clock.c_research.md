# Research: sources/bpf-next/drivers/clk/spear/spear1310_clock.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spear/spear1310_clock.c`
Purpose: full SPEAr1310 machine clock topology builder. It defines register offsets/bitfields, rate tables, parent-name arrays, and a large `spear1310_clk_init()` routine that registers every fixed-rate, mux, synth, gate, and derived clock.

Important symbols/configuration: dense macro block names SoC register layout; tables such as `pll_rtbl`, `pll4_rtbl`, `aux_rtbl`, `clcd_rtbl`, `adc_rtbl`, and `gen_rtbl` encode supported operating points; parent arrays document mux choices for CPU, UART, GMAC, CLCD, I2S, RAS peripherals, etc.; `_lock` serializes MMIO access.

Dependencies: Linux clkdev/CCF helpers, SPEAr custom synth helpers from `clk.h`, and the device-name conventions used in `clk_register_clkdev()`.

Integration role: board/machine-specific constructor binding abstract clock helpers to SPEAr1310 hardware blocks and consumer device names.

Risks/study notes: device lookup strings are part of the integration contract; many rates are comments-only justifications for hard-coded divider tables; the file mixes root clocks, peripheral clocks, and RAS-area clocks in one init path, so ordering matters for parent availability.
