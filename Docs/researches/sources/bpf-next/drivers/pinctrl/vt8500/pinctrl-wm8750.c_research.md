# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8750.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8750.c`
Purpose: WM8750 SoC pinctrl data for the WMT core.

Important symbols/configuration: `wm8750_banks[]` extends to eleven banks. Pins cover external GPIO/wakeup, video I/O, SPI0 with multiple chip selects (`spi0_ss`, `spi0_ssb`, `spi0_ss2`, `spi0_ss3`), SD0/SD1/SD2, I2C0-2, UART0-3, and PWM outputs. `wm8750_pins[]` and `wm8750_groups[]` are parallel arrays. Probe is the standard WMT wrapper.

Dependencies/integration: Registered for `wm,wm8750-pinctrl`; depends on `wmt_pinctrl_probe()`.

Risks/study notes: The presence of many SD ports and multiple SPI chip-select variants increases the chance of mux conflicts elsewhere in the unseen core or DT usage. This file itself is static metadata.
