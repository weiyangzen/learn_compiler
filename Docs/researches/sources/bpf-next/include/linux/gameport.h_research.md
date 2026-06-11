# Research: sources/bpf-next/include/linux/gameport.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gameport.h`
Purpose: legacy gameport bus/device API for joystick-style hardware and drivers. Key symbols/configuration: `struct gameport`, `struct gameport_driver`, open/close/register helpers, polling support, driver pinning, and the `module_gameport_driver()` macro; registration is compiled only when `CONFIG_GAMEPORT` is reachable. Dependencies/integration: integrates with device core, timers, module ownership, and raw port callbacks (`trigger`, `read`, `cooked_read`, `calibrate`). Risks/study notes: old subsystem with parent/child chaining and polling timer state; note the locking split between `drv_mutex` and `timer_lock`, and that many helpers become no-ops if the subsystem is absent.
