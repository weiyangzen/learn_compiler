# Research: sources/bpf-next/drivers/rtc/rtc-asm9260.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-asm9260.c`
- Purpose: Alphascale ASM9260 MMIO RTC driver with direct register-mapped time/alarm fields.
- Important symbols: consolidated-time register decode in `asm9260_rtc_read_time`; time/alarm ops; `asm9260_rtc_irq`; probe-time clock/reset handling via `HW_CCR`.
- Dependencies/config: depends on an `ahb` clock, MMIO access, platform IRQ, and direct register semantics rather than regmap.
- Integration role: enables/reset the RTC block, disables alarm matching by default, registers the RTC device, and converts alarm IRQs into RTC core notifications.
- Risks/study notes: year/month/day fields are written/read as raw register values without BCD conversion. Probe leaves periodic increment IRQ register `HW_CIIR` at zero and uses it later as a pending indicator in alarm paths, so understanding the hardware interrupt model is important.
