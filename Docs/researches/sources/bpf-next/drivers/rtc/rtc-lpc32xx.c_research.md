# Research: sources/bpf-next/drivers/rtc/rtc-lpc32xx.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-lpc32xx.c`
- Purpose: LPC32xx RTC driver with persistent power-domain-aware initialization, basic alarm support, and PM hooks.
- Important symbols/configuration: dual counter model (`UCOUNT`/`DCOUNT`), match register `MATCH0` for alarm, persistent init key `LPC32XX_RTC_KEY_ONSW_LOADVAL`, PM ops for suspend/resume/freeze/thaw.
- Dependencies/integration: platform MMIO/IRQ, RTC core, optional wakeup on alarm, separate always-on RTC domain semantics.
- Risks/study notes: first probe conditionally reinitializes hardware only if magic key is absent; alarm IRQ handler disables alarm and writes `0xFFFFFFFF` to prevent retriggering; `alarm_enabled` is driver state, so thaw/re-enable logic depends on software state staying coherent across PM phases.
