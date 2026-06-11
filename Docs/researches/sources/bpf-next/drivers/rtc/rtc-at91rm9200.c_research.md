# Research: sources/bpf-next/drivers/rtc/rtc-at91rm9200.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-at91rm9200.c`
- Purpose: full-featured AT91 on-chip RTC driver with time, alarm, interrupt masking/shadowing, suspend handling, and optional correction support on newer compatibles.
- Important symbols: global/static state around `at91_rtc_regs`, completions `at91_rtc_updated`/`at91_rtc_upd_rdy`, `at91_rtc_write_ier`/`write_idr`, `at91_rtc_decodetime`, time/alarm ops, `at91_rtc_setoffset`/`readoffset`, `at91_rtc_interrupt`.
- Dependencies/config: MMIO, shared IRQ, slow clock, DT match config (`use_shadow_imr`, `has_correction`), PM suspend/wakeup.
- Integration role: uses hardware update/acknowledge sequencing to safely stop and restart time/calendar while setting time, exposes alarm and optional correction support, and caches wake events across suspend.
- Risks/study notes: this file is stateful and mostly singleton-like because many variables are file-static, not per-device. Shadow IMR handling exists specifically for SoCs where `IMR` cannot be trusted directly. Offset conversion is hardware-specific and only enabled for certain compatibles.
