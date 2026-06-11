# Research: sources/bpf-next/drivers/rtc/rtc-gamecube.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-gamecube.c`
Purpose: RTC driver for GameCube/Wii/Wii U EXI-attached SRAM/RTC device, with a custom regmap bus over EXI transactions and bias correction from SRAM. Important symbols: low-level `exi_read()/exi_write()`, RTC register constants like `RTC_COUNTER` and `RTC_SRAM_BIAS`, `gamecube_rtc_read_offset_from_sram()` handling SRNPROT/Wii U bootloader expectations, and `RTC_VL_READ` support via `gamecube_rtc_ioctl()`. Dependencies/integration: regmap custom bus, OF resource discovery, RTC core, platform EXI mapping. Risks/study notes: the spin-wait loops in EXI access have no timeout; the Wii U path assumes firmware already copied `/config/rtc.xml` bias into SRAM; `devm_rtc_register_device(rtc)` return value is ignored in probe.
