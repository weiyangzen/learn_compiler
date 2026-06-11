# Research: sources/bpf-next/drivers/rtc/rtc-fsl-ftm-alarm.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-fsl-ftm-alarm.c`
Purpose: alarm-only RTC facade built on an NXP/Freescale FlexTimer module, using system wall clock for current time and the timer for wake alarms. Important symbols: `ftm_counter_{enable,disable}()`, `ftm_irq_acknowledge()` erratum workaround, `ftm_rtc_set_alarm()` converting delta-seconds to timer cycles, and wake-IRQ setup in probe. Dependencies/integration: `<linux/fsl/ftm.h>` register definitions, PM wake IRQ APIs, RTC core. Risks/study notes: `read_time()` is synthetic (`ktime_get_real_seconds()`), `read_alarm()` is a stub, and the alarm window is intentionally limited to about 262 seconds because the effective counter is 16-bit at 250 Hz.
