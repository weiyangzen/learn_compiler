# Research: sources/bpf-next/drivers/rtc/rtc-rtd119x.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rtd119x.c`
Platform/MMIO RTC driver for Realtek `realtek,rtd1295-rtc`; it exposes only time read/set and models the hardware as seconds/minutes/hours plus a day counter from `base_year = 2014`. Important symbols are the register offsets/masks, `rtd119x_rtc_days_in_year()`, the read-side retry loop that rechecks seconds for a stable snapshot, and `rtd119x_rtc_set_enabled()`/`rtd119x_rtc_reset()` for bring-up after `RTCPWR` loss. Integration is minimal: `clk_prepare_enable()`, `devm_platform_ioremap_resource()`, and `devm_rtc_device_register()`, with visible constraints that there is no alarm support and `set_time()` depends on `tm_yday` already being coherent.
