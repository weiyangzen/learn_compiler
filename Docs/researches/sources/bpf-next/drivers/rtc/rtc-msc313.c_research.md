# Research: sources/bpf-next/drivers/rtc/rtc-msc313.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-msc313.c`
- Purpose: Simple MMIO RTC driver for MStar/SigmaStar ARMv7 SoCs with 32-bit second counter and alarm.
- Important symbols: `REG_RTC_*` offsets, control bits like `LOAD_EN_BIT`/`READ_EN_BIT`, `struct msc313_rtc`, `msc313_rtc_interrupt()`.
- Dependencies/integration: platform MMIO + IRQ + one enabled input clock; RTC range capped to `U32_MAX`.
- Risks: `read_time()` and `set_time()` busy-wait on hardware-cleared bits with no timeout; `read_alarm()` reports `enabled` only and does not populate `pending`; device returns `-EINVAL` until the counter has been enabled once.
- Study notes: time/alarm values are split across 16-bit low/high registers; driver latches reads via `READ_EN_BIT` and loads writes via `LOAD_EN_BIT`.
