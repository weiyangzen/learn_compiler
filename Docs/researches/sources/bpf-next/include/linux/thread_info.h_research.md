# Research: sources/bpf-next/include/linux/thread_info.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/thread_info.h`
- Purpose: common low-level thread flag/syscall-work accessors and miscellaneous thread-info helpers.
- Important symbols: `current_thread_info()`, syscall-work bit enum and masks under `CONFIG_GENERIC_ENTRY`, restart helper `set_restart_fn()`, thread-flag set/test/clear wrappers, `read_ti_thread_flags()`, `tif_need_resched()`, fallback definitions for `TIF_NEED_RESCHED_LAZY` and `TIF_RSEQ`.
- Dependencies: architecture `asm/thread_info.h`/`asm/current.h`, bitops, restart blocks, task/thread_info layout.
- Integration role: entry/exit code, signal/restart logic, and scheduling paths manipulate per-thread low-level flags through these wrappers.
- Risks/study notes: behavior changes significantly between `CONFIG_GENERIC_ENTRY` and legacy TIF-based syscall work; some helpers are marked `__always_inline` and intended for `noinstr` contexts, so instrumentation assumptions matter.
