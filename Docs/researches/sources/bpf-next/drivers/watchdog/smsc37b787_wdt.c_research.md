# Research: sources/bpf-next/drivers/watchdog/smsc37b787_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/smsc37b787_wdt.c`
Older Super-I/O watchdog driver using direct config-port programming for the SMSC 37B787 and still exposing the classic miscdevice `/dev/watchdog` interface. The code is layered into low-level Super-I/O helpers, medium-level GPIO/watchdog register setters, and high-level lifecycle functions like `wb_smsc_wdt_initialize()`, `*_enable()`, `*_disable()`, `*_reset_timer()`, with timeout and unit handling in globals protected by `io_lock`. It integrates via reboot notifiers and explicit `request_region()` on fixed ports; notable risks are disabled-but-present minute-mode code, pervasive global state, and legacy userspace API handling rather than watchdog core facilities.
