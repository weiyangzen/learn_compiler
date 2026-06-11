# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-pericfg.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-pericfg.c`
MT6735 peripheral clock/reset provider with a large gate table for UART/I2C/PWM/MSDC/USB and a two-bank reset map. It integrates through the generic simple probe path, and the main study point is how pericfg exposes both functional clocks and reset indices for serial/storage peripherals in one descriptor.
