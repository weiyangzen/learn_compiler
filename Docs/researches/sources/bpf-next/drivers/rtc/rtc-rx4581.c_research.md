# Research: sources/bpf-next/drivers/rtc/rtc-rx4581.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rx4581.c`
Simple SPI RTC driver for Epson RX4581, structurally close to older RX8581 logic but limited to time read/set. The key routines are `rx4581_get_reg()`/`set_reg()` for the bus protocol, `rx4581_get_datetime()` with update-flag retrying to avoid torn reads, and `rx4581_set_datetime()` which toggles `STOP` and clears `VLF`. Integration is only `module_spi_driver()` plus `devm_rtc_device_register()`; visible limitations are no alarm/IRQ/nvmem exposure and a year window biased to `1970..2069` (`tm_year < 70` gets mapped into the 2000s).
