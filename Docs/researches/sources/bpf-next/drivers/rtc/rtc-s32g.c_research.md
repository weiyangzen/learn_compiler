# Research: sources/bpf-next/drivers/rtc/rtc-s32g.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-s32g.c`
Platform RTC driver for NXP S32G2/S32G3 that behaves more like a wakeup/alarm counter than a persistent calendar; `read_time()` synthesizes wall time from `ktime_get_real_seconds()` plus a saved suspend delta. Important symbols are the RTCC/RTCS/APIVAL register fields, SoC data with divider policy, `sleep_sec` bookkeeping across suspend/resume, and `rtc_clk_src_setup()` which reprograms the RTC after resume because suspend-to-RAM may reset the block. Visible risks are that `alarm_irq_enable()` ignores its `enabled` argument and always enables API/APIIE, `read_alarm()` uses inverted-looking pending logic, and the clock-source scan returns `-EOPNOTSUPP` as soon as it encounters a reserved source instead of obviously skipping it.
