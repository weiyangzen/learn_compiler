# Research: sources/binutils-gdb/sim/cris/traps.c

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/cris/traps.c`
Purpose: CRIS exception, syscall, signal, mmap, and lightweight threading implementation. It is the target-specific OS personality for `break 13` trap handling and related callbacks.

Important symbols/configuration: Large constant tables define CRIS/Linux syscall numbers, signal numbers/flags, mmap/prot bits, scheduler/rlimit values, errno/open/stat translation maps, and fixed target time/version strings. Key functions are `cris_break_13_handler`, `deliver_signal`, `schedule`/`reschedule`, `create_map`/`unmap_pages`/`is_mapped`, `make_first_thread`, `cris_unknown_syscall`, `cris_pipe_nonempty`, `cris_pipe_empty`, and `cris_set_callbacks`. `TARGET_TIME_MS` uses syscall count as simulated time.

Dependencies: Uses GNU sim callback syscall layer (`cb_syscall`, `CB_TARGET_DEFS_MAP`), core memory helpers (`sim_core_*`), CRIS per-CPU state from `sim-main.h`, host libc/syscalls for fallback behavior, and callback hooks for pipe/time/getpid/stat/open translation.

Integration role: This file supplies the runtime services expected by CRIS Linux/newlib binaries. Generic callbacks handle common syscalls first; when they return `ENOSYS`, CRIS-specific emulation fills in missing pieces like `mmap2`, `clone`, signal handling, `brk`, procfs-ish `readlink`, scheduler/rlimit stubs, and pipe-driven thread blocking. `cris_set_callbacks` installs all target-specific callback tables and hooks.

Risks: Emulation scope is deliberately narrow and test-driven; many valid kernel behaviors still abort or halt. Threading is cooperative and only reschedules at syscalls. Signal handling is simplified: no nested handlers, limited `sigaction` flags, no real queueing, synthetic signal frames, and extensive reliance on saved simulator-side CPU contexts. Memory mapping logic is page-granular, linked-list based, and assumes 8 KiB pages; malformed lengths often abort instead of returning target errors.

Study notes: The central pattern is “generic callback first, CRIS fallback second.” For behavior questions, start in `cris_break_13_handler` and follow the syscall case. The mmap/thread/signal subsystems are self-contained enough to study independently.
