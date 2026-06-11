# Research: sources/bpf-next/drivers/input/input.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input.c`
- Purpose: main Linux input core: device/handler registration, event state machine, open/close/grab, sysfs/procfs/uevent surfaces, autorepeat, inhibit, and character-device class plumbing.
- Important symbols: global lists/mutexes, `input_handle_event()` and disposition logic, `input_pass_values()`, open/close/grab APIs, registration paths for devices/handlers/handles, minor allocator, sysfs/procfs formatting, PM hooks, and helper APIs like `input_set_capability()`, `input_set_timestamp()`, `input_enable_softrepeat()`.
- Dependencies: `input-compat`, poller and MT helpers, device core, RCU, IDA, procfs, PM, `input_class`.
- Integration role: central broker between physical drivers, helper libraries, and handlers like evdev/joydev/leds; almost every other file here calls into it.
- Risks/study notes: event routing combines state filtering, batching, flush-on-`SYN_REPORT`, and handler/device fanout under `event_lock`; registration and teardown have separate mutex and RCU phases; good reading order is `input_event()` -> `input_handle_event()` -> `input_event_dispose()` -> handler registration/open paths.
