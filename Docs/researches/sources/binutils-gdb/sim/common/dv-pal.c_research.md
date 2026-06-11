# Research: sources/binutils-gdb/sim/common/dv-pal.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/dv-pal.c`
- Purpose: models a PAL-style firmware support device that exposes reset, CPU identity/count, interrupt injection, console FIFO/status, and timer/countdown registers.
- Important symbols: register offsets are defined in the enum (`hw_pal_reset_register`, `hw_pal_int_register`, `hw_pal_countdown`, etc.); `hw_pal_device` carries console buffers, two `hw_pal_counter`s, and an attached `disk` pointer; `hw_pal_finish` installs MMIO handlers, ports, optional polled input, and marks the periodic timer.
- Dependencies/integration: uses `hw-main.h` device APIs, `sim-io.h` for console I/O, `hw-tree.h` to read `/openprom/options/smp`, and the event queue API for timer expiration via `do_counter_event`.
- Risks/study notes: the documented offsets and some code offsets disagree (`nr_cpu`/`write_status` are at `0xa`/`0x1a` in code, not `0xc`/`0x1c`); the interrupt register documentation says low byte=port and high byte=level, but the write path uses `byte[0]` as port and `byte[1]` as level; `do_counter_write` and the periodic reschedule path never store the returned event handle into `counter->handler`, so descheduling/reset semantics look broken.
