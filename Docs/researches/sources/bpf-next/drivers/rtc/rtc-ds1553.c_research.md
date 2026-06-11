# Research: sources/bpf-next/drivers/rtc/rtc-ds1553.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1553.c`
Purpose: platform/MMIO RTC+NVRAM driver for DS1553 with optional alarm IRQ support. Important symbols: fixed window layout around `RTC_OFFSET`, `rtc_plat_data` caching alarm fields in software, `ds1553_rtc_update_alarm()` pushing cached state to hardware, and `ds1553_nvram_{read,write}()` exposing the lower memory area as nvmem. Dependencies/integration: platform IRQ/resource APIs, RTC core, jiffies pacing for coherent reads, and nvmem registration sized to `RTC_OFFSET`. Risks/study notes: alarm configuration is partly software-shadowed rather than reconstructed from hardware at probe; `ds1553_rtc_set_alarm()` sets `RTC_AF` in `irqen` when enabled but never clears it when disabled; no range metadata or battery-backed status is exported beyond a warning.
