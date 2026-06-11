# Research: sources/bpf-next/drivers/rtc/rtc-mxc.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mxc.c`
- Purpose: Legacy Freescale i.MX RTC driver for `imx1`/`imx21` style day/hour-minute/second counters plus alarm and periodic interrupts.
- Important symbols: register offsets `RTC_*`, device types `IMX1_RTC`/`IMX21_RTC`, helpers `get_alarm_or_time()` and `set_alarm_or_time()`, IRQ enable wrapper `mxc_rtc_irq_enable()`.
- Dependencies/integration: platform MMIO, `ipg` and `ref` clocks, DT matches `fsl,imx1-rtc` / `fsl,imx21-rtc`, optional wake IRQ.
- Risks: `pdata->g_rtc_alarm` is stored but unused in this file; `rtc->start_secs` for IMX1 is computed with `mktime64(tm.tm_year, ...)`, which is suspicious because `tm_year` is years since 1900; no explicit lock beyond `rtc->irq_lock`.
- Study notes: time is converted through a day + hh:mm + ss representation; `read_time()` and `set_time()` loop until a stable composite value is seen.
