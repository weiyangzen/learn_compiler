# Research: sources/bpf-next/drivers/rtc/rtc-core.h

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-core.h`
- Purpose: internal RTC-core header that conditionally exposes device/proc/sysfs support hooks based on Kconfig.
- Important symbols/config: `rtc_dev_init()`, `rtc_dev_prepare()`, `rtc_proc_add_device()`, `rtc_proc_del_device()`, and `rtc_get_dev_attribute_groups()` become either extern declarations or no-op/static-NULL stubs depending on `CONFIG_RTC_INTF_*`.
- Dependencies/integration/risk notes: this is compile-time plumbing for RTC core subfeatures; the main study value is understanding how optional interfaces disappear cleanly when disabled.
