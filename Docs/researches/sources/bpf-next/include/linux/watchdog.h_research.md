# Research: sources/bpf-next/include/linux/watchdog.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/watchdog.h`
Generic watchdog subsystem contract for drivers and core code. The main abstractions are `struct watchdog_ops` and `struct watchdog_device`, with helpers for status bits (`WDOG_ACTIVE`, `WDOG_NO_WAY_OUT`, etc.), timeout validation, driver-data storage, pretimeout notification, registration, suspend/resume, and restart priority. Integration spans the device model, reboot/restart notifiers, and optional pretimeout governors; study notes are that `start` is mandatory while many ops are optional, and timeout validation mixes seconds with millisecond hardware limits, so unit handling matters.
