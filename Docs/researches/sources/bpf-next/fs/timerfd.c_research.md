# Research: sources/bpf-next/fs/timerfd.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/timerfd.c`
- Purpose: timerfd syscall and file implementation for hrtimer/alarm-backed timer objects.
- Important symbols: `struct timerfd_ctx` stores timer/alarm union, interval, cancellation state, waitqueue, tick count, and RCU/list hooks; `timerfd_triggered()` sets `expired` and wakes readers; `timerfd_clock_was_set()` delivers cancel-on-set behavior via global `cancel_list`; `do_timerfd_settime()/do_timerfd_gettime()` manage programming/querying; syscalls `timerfd_create`, `timerfd_settime`, `timerfd_gettime` and 32-bit compat entry points expose the ABI.
- Dependencies: hrtimer, alarmtimer, anon inode files, waitqueues/poll, time namespaces, capabilities (`CAP_WAKE_ALARM`), RCU, workqueues, proc fdinfo, optional checkpoint/restore ioctl.
- Integration role: fd-based timer interface with support for periodic timers, absolute timers, alarm clocks, and cancellation when realtime jumps.
- Risks: lock ordering is centered on `ctx->wqh.lock`; read/settime paths must handle in-flight callbacks and periodic rearm carefully. Cancel-on-set uses `moffs == KTIME_MAX` as a sentinel and readers must treat `-ECANCELED` specially.
- Study notes: understand the distinction between normal hrtimers and alarm-backed clocks, and why periodic timers are rearmed in read/gettime rather than in the callback.
