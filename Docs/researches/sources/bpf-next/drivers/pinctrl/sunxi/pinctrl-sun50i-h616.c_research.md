# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h616.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h616.c`
Main H616 pinctrl driver with extensive bank coverage and explicit IRQ remapping.

Important symbols/configuration: `h616_pins[]` spans banks A/C/D/E/F/G/H/I and exposes EMAC0/EMAC1, NAND/MMC, LCD/LVDS, CSI, TS, multiple UART/I2C/I2S/SPI/PWM blocks, SIM, HDMI, IR, clock outputs, and DMIC; `h616_irq_bank_map[] = { 0, 2, 3, 4, 5, 6, 7, 8 }`; descriptor sets `.irq_read_needs_mux = true` and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`.

Dependencies/integration: standard sunxi common-core init; compatible is `"allwinner,sun50i-h616-pinctrl"`.

Risks: the IRQ map skips bank 1, so consumers must not assume contiguous routing; comments note PA pins internally connected to AC200, which is important board-level context for EMAC1/I2C reuse; the large multifunction table is easy to regress via copy/paste edits.

Study notes: H616 is one of the densest hand-authored tables here; it mixes internal wiring notes, newer clock/debug functions, and dual-EMAC exposure.
