# Research: sources/bpf-next/drivers/rtc/rtc-lpc24xx.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-lpc24xx.c`
- Purpose: RTC driver for LPC178x/18xx/43xx-family hardware with MMIO time/alarm support.
- Important symbols/configuration: consolidated time register decode macros `CT0_*`, `CT1_*`, `CT2_*`; clock control bits `LPC24XX_CLKEN`/`LPC178X_CCALEN`; alarm mask register `AMR` uses `0` to enable matching and `0xff` to disable all alarm fields.
- Dependencies/integration: platform resources, two clocks (`rtc` and `reg`), RTC core, IRQ for alarm delivery.
- Risks/study notes: code writes raw `tm_mon`/`tm_year` values without visible normalization, so semantics depend on hardware expecting `struct rtc_time` style or caller validation; `read_alarm()` checks `LPC24XX_RTCCIF` for pending, although interrupt handler uses `LPC24XX_RTCALF` for alarm cause.
