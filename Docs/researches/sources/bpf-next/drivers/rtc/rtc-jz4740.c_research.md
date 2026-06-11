# Research: sources/bpf-next/drivers/rtc/rtc-jz4740.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-jz4740.c`
- Purpose: Ingenic JZ47xx/JZ4780 platform RTC driver with time/alarm support, wake IRQ hookup, optional poweroff handling, and optional exported `clk32k`.
- Important symbols/configuration: `struct jz4740_rtc`, SoC type enum, write sequencing via `jz4740_rtc_wait_write_ready()` and `jz4780_rtc_enable_write()`, scratchpad magic `0x12345678` used to validate initialized time, DT compatibles in `jz4740_rtc_of_match`, wake/reset timing properties `ingenic,reset-pin-assert-time-ms` and `ingenic,min-wakeup-pin-assert-time-ms`.
- Dependencies/integration: platform/MMIO driver using Linux RTC core, common clock framework, DT wakeup/power-controller properties, `dev_pm_set_wake_irq()`, and global `pm_power_off`.
- Risks/study notes: read path rejects uninitialized RTC via scratchpad check; seconds register is double-read to avoid torn updates; `jz4740_rtc_ctrl_set_bits()` preserves interrupt flag bits to avoid accidental clear; `dev_for_power_off`/`pm_power_off` is global state; wakeup/reset tick masking code clamps by mask value rather than explicit max count semantics.
