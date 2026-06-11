# Research: sources/bpf-next/drivers/rtc/dev.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rtc/dev.c`
- Purpose: `/dev/rtcN` character-device ABI implementation.
- Important symbols: `rtc_dev_open/read/poll/ioctl/release`, `rtc_dev_prepare()`, and `rtc_dev_init()`. Under `CONFIG_RTC_INTF_DEV_UIE_EMUL`, `rtc_uie_task()` and `rtc_uie_timer()` emulate update interrupts by polling the RTC.
- Core logic: open enforces single-user access with `RTC_DEV_BUSY`; read blocks on `irq_queue` until legacy IRQ data arrives; poll reports readable IRQ state; ioctl implements generic RTC time/alarm/periodic/update/alarm-enable/parameter operations and only falls back to driver `ops->ioctl` last. Release disables repeating IRQ/UIE state and clears the busy flag.
- Dependencies/integration: depends on RTC core helpers (`rtc_read_time`, `rtc_set_alarm`, `rtc_irq_set_state`, `rtc_update_irq_enable`, etc.) and is only included when `RTC_INTF_DEV` is enabled in Kconfig/Makefile.
- Risks: reads consume and clear `irq_data`, so applications that under-read semantics may lose event aggregation detail. UIE emulation is polling-based and can be expensive. ABI behavior can vary depending on how much a specific driver implements in `rtc_class_ops`.
- Study notes: this is the concrete legacy/user ABI layer; map ioctls here before diving into individual RTC drivers.
