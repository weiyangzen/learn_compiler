# Research: sources/bpf-next/drivers/rtc/rtc-pic32.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pic32.c`
- Purpose: platform RTC driver for PIC32 MMIO RTC hardware with time, alarm, periodic interrupt frequency programming, and explicit clock gating around register access.
- Important symbols/config: `PIC32_RTCCON*` and `PIC32_RTCALRM*` control the block; `pic32_rtc_alarm_clk_enable()` separately keeps the RTC clock active while alarming; `pic32_rtcops` includes `proc` output.
- Dependencies: MMIO, platform clock API, platform IRQ/resource handling, RTC core, PIC32-specific `PIC32_SET/PIC32_CLR` register accessor macros from platform headers.
- Integration role: `probe()` maps MMIO, enables clock, unlocks/configures the RTC, registers the RTC, sets periodic frequency, and installs a single alarm IRQ handler that reports `RTC_AF|RTC_IRQF`.
- Risks: `pic32_rtc_setalarm()` clears alarm registers and toggles alarm enable, but never programs `alrm->time` into the alarm MMIO registers; the read path decodes stored alarm time, so set/read are not symmetric. `pic32_rtc_getalarm()` also leaves `tm_year` without the `+100` adjustment used by normal time reads.
- Study notes: this driver is more “SoC block” than “external RTC chip”; almost every access is bracketed by `clk_enable()/clk_disable()`, which is central to its behavior and power model.
