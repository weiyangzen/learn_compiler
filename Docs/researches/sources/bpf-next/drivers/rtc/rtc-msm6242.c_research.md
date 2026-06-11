# Research: sources/bpf-next/drivers/rtc/rtc-msm6242.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-msm6242.c`
- Purpose: RTC driver for Oki MSM6242, operating directly on nibble-wide BCD digit registers.
- Important symbols: register enum `MSM6242_*`, control bits in registers `CD/CE/CF`, `struct msm6242_priv`, `msm6242_lock()`/`unlock()`.
- Dependencies/integration: platform MMIO driver using raw reads/writes and legacy `devm_rtc_device_register()`.
- Risks: no alarm support, offset support, or explicit range metadata; `msm6242_set_time()` mutates `tm->tm_year` in place when normalizing to two digits; probe uses `devm_ioremap()` on a resource instead of the more typical platform helper.
- Study notes: `msm6242_lock()` asserts HOLD and retries around BUSY for a bounded number of iterations; 12-hour mode is converted to/from 24-hour `rtc_time`.
