# Research: sources/bpf-next/drivers/rtc/rtc-ds1685.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1685.c`
Purpose: full-featured platform RTC driver for DS1685/DS1687-family parts with direct/indirect register access, banked NVRAM, alarms, extended IRQs, procfs/sysfs reporting, and platform poweroff hooks. Important symbols: access abstraction `rtc->read/write`, bank helpers `ds1685_rtc_switch_to_bank{0,1}()`, access fencing `ds1685_rtc_begin/end_data_access()`, extended IRQ dispatcher `ds1685_rtc_extended_irq()`, NVRAM handlers, and probe-time policy driven by `struct ds1685_rtc_platform_data` plus `<linux/rtc/ds1685.h>`. Dependencies/integration: RTC core locking, platform data callbacks, nvmem, procfs, sysfs groups, threaded IRQs, and exported `ds1685_rtc_poweroff()`. Risks/study notes: the code is feature-rich but stateful and bank-sensitive; `ds1685_nvram_write()` appears to write bank0 non-time bytes repeatedly to `NVRAM_BANK0_BASE` without adding `pos`, which looks like a likely bug; poweroff and some failure paths intentionally spin forever.
