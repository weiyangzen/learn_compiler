# Research: sources/bpf-next/drivers/rtc/Kconfig

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rtc/Kconfig`
- Purpose: configuration source for the RTC subsystem and its drivers.
- Important symbols/configuration: `RTC_CLASS` gates the subsystem and selects `RTC_LIB`; `RTC_HCTOSYS`, `RTC_HCTOSYS_DEVICE`, `RTC_SYSTOHC`, `RTC_SYSTOHC_DEVICE`, `RTC_DEBUG`, `RTC_NVMEM`, and `RTC_LIB_KUNIT_TEST` define core behavior. Interface symbols include `RTC_INTF_SYSFS`, `RTC_INTF_PROC`, `RTC_INTF_DEV`, and `RTC_INTF_DEV_UIE_EMUL`.
- Dependencies/integration: this file decides whether RTC core pieces such as `class.c` and `dev.c` are built, and which driver objects from `drivers/rtc/Makefile` are eligible. Many entries select secondary frameworks like `NVMEM`, `REGMAP_*`, `WATCHDOG_CORE`, or `IRQ_DOMAIN`.
- Risks: defaults vary by architecture and related subsystem config, so behavior is highly build-dependent. Some symbols document compatibility traps, notably `RTC_DRV_DS1307_CENTURY`.
- Study notes: treat it as the feature matrix for the RTC core and the authoritative source of module names/help text for the driver list.
