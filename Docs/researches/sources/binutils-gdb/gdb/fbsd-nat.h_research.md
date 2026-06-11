# Research: sources/binutils-gdb/gdb/fbsd-nat.h

Source group: `group-000302-b150ebbeeefa`
Grouped report: `Docs/researches/groups/group-000302-b150ebbeeefa_research.md`

## `sources/binutils-gdb/gdb/fbsd-nat.h`
- Purpose: declares the FreeBSD native target class and its helper API, plus portability feature macros for SIGTRAP/siginfo handling.
- Important symbols: `USE_SIGTRAP_SIGINFO` feature-selection macro; class `fbsd_nat_target` with overrides for process info, transfers, thread control, async support, inferior lifecycle, resume/wait, exec/fork/syscall catchpoints, register-set helpers, and multi-process/randomization capabilities; extension hooks `low_new_fork`, `low_delete_thread`, `low_prepare_to_resume`; pending-event struct/list; `fbsd_nat_get_siginfo`.
- Dependencies: depends on `inf-ptrace.h`, `regcache.h`, `regset.h`, FreeBSD `<osreldate.h>` and `<sys/proc.h>`, plus STL `optional` and `list`.
- Integration role: public contract for the FreeBSD ptrace backend and a base for arch-specific subclasses. It exposes reusable register-transfer helpers and defines where machine-dependent targets plug in.
- Risks: the header reflects substantial conditional compilation and version skew; behavior available to subclasses or callers changes with kernel/libc feature macros. Pending-event handling is private and central, so backend correctness depends on the `.c` implementation honoring these invariants.
- Study notes: this file is best read alongside `fbsd-nat.c`; by itself it cleanly reveals the target surface area and where subclass customization is expected.
