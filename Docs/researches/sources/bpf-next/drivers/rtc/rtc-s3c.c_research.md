# Research: sources/bpf-next/drivers/rtc/rtc-s3c.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-s3c.c`
Samsung internal RTC platform driver for S3C6410/Exynos3250-family blocks, with SoC-specific behavior abstracted through `struct s3c_rtc_data` hooks and register definitions from the companion header. Key implementation points are clock gating through `rtc` / `rtc_src`, BCD MMIO time read/write, per-field alarm programming via `RTCALM`, suspend/resume wakeup handling, and SoC-specific enable/disable sanitization of `RTCCON`. Study risks: time read only retries when seconds read as zero, the driver explicitly supports only years 2000+, and `s3c_rtc_setaie()`’s clock enable/disable flow is subtle enough to merit scrutiny for balance and wake-path correctness.
