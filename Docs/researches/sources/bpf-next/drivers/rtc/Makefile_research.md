# Research: sources/bpf-next/drivers/rtc/Makefile

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rtc/Makefile`
- Purpose: RTC build manifest.
- Important symbols/configuration: `ccflags-$(CONFIG_RTC_DEBUG) := -DDEBUG`; `rtc-core-y := class.o interface.o`; optional `rtc-core-*` fragments add `nvmem.o`, `dev.o`, `proc.o`, and `sysfs.o`. `obj-$(CONFIG_RTC_LIB_KUNIT_TEST)` enables the test object.
- Dependencies/integration: maps Kconfig symbols to objects/modules and distinguishes the composite `rtc-core.o` from standalone driver objects.
- Risks: object names do not always mirror config names (`RTC_DRV_BBNSM -> rtc-nxp-bbnsm.o`, `RTC_DRV_POLARFIRE_SOC -> rtc-mpfs.o`), which matters when tracing built artifacts or module names.
- Study notes: the “Keep the list ordered” comment is real maintenance intent; this file is the quickest way to confirm which source file implements a given RTC config symbol.
