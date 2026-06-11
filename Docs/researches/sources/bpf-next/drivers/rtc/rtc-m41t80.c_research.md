# Research: sources/bpf-next/drivers/rtc/rtc-m41t80.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-m41t80.c`
- Purpose: I2C RTC driver for ST M41T80-family chips, with optional alarm IRQ, square-wave clock export, battery status reporting, and optional watchdog support.
- Important symbols/configuration: feature flags (`M41T80_FEATURE_*`) selected by ID/DT match; RTC/alarm BCD register maps; oscillator failure handling via `M41T80_FLAGS_OF`; square-wave clock ops under `CONFIG_COMMON_CLK`; watchdog path under `CONFIG_RTC_DRV_M41T80_WDT`.
- Dependencies/integration: SMBus block/byte ops, RTC core, OF clock provider, optional PM wake IRQ, optional misc watchdog device plus reboot notifier.
- Risks/study notes: `read_time()` rejects time if oscillator-failure bit is set; `set_time()` may add 4 seconds and perform a 4-second kickstart delay to clear `OF`; watchdog implementation uses global `save_client` and singleton misc device, so it is effectively single-instance.
