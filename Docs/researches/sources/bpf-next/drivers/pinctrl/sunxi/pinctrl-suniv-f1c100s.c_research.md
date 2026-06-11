# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-suniv-f1c100s.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-suniv-f1c100s.c`
Purpose: static pinctrl for the small F1C100s/suniv SoC, with unusually diverse alternate functions per pad. Important symbols are `suniv_f1c100s_pins[]` and `suniv_f1c100s_pinctrl_data` (`irq_banks = 3`); muxes go up to function `0x6` and cover RTP, DRAM, LCD, CSI, I2S, RSB, IR, SPI, UART, MMC, and PWM. Integration is a single-compatible `sunxi_pinctrl_init()` driver. Study notes: this file is worth checking closely for naming/typo oddities in function labels and for pins that intentionally omit a `gpio_in` alternative, since both affect user-visible function enumeration.
