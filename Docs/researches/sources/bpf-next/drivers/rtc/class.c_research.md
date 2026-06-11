# Research: sources/bpf-next/drivers/rtc/class.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rtc/class.c`
- Purpose: RTC base class, lifecycle management, managed registration, and optional system-time synchronization hooks.
- Important symbols: `rtc_class`, `rtc_allocate_device()`, `devm_rtc_allocate_device()`, `__devm_rtc_register_device()`, and deprecated `devm_rtc_device_register()`. `rtc_device_get_id()` honors OF aliases; `rtc_device_get_offset()` computes expanded time ranges from `start-year`.
- Core logic: allocates `rtc_device`, initializes locks, waitqueues, timerqueue, AIE/UIE/PIE timers, default features, and char-device metadata. Registration validates ops/features, initializes alarm state, prepares `/dev/rtcN`, adds proc entry, logs registration, and optionally runs `rtc_hctosys()` on the configured device. PM hooks snapshot RTC/system deltas and inject sleep time on resume.
- Dependencies/integration: works with `rtc-core.h` helpers, proc/dev registration, and the global RTC class. It is the root lifecycle path for RTC drivers.
- Risks: char-device add failure is non-fatal, so an RTC can register without `/dev/rtcN`. Range expansion via `start-year` only works when drivers provide meaningful `range_min`/`range_max`. HCTOSYS only applies to the configured device name.
- Study notes: this file defines the managed-driver pattern for RTCs; userspace ABI details live in `dev.c`.
