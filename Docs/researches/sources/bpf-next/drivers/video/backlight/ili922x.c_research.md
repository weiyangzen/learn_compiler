# Research: sources/bpf-next/drivers/video/backlight/ili922x.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/ili922x.c`
SPI LCD controller driver for ILITEK 9221/9222 family, with low-level register read/write protocol, chip-ID detection, and LCD power callbacks. Core pieces are `START_BYTE()` framing, `CHECK_FREQ_REG()` clamping register-access SPI frequency, `ili922x_read()/write()`, and `ili922x_display_init()` which programs a full register set then switches GRAM writes. Dependencies include SPI, module parameters `ili922x_id` and `tx_invert`, the LCD class, and datasheet-specific register constants. Risks/study notes: probe trusts register reads before any explicit reset, error accumulation in `ili922x_poweron/off()` is additive rather than short-circuiting, and undocumented register `0x56` is written during power-up.
