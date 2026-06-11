# Research: sources/binutils-gdb/gdb/netbsd-nat.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/netbsd-nat.h`
Purpose: declaration of `nbsd_nat_target`, the NetBSD ptrace target class. Important surface: overrides for thread naming/liveness, attach/resume/wait, `info proc`, memory-region discovery, xfer, dumpcore, and syscall/exec catchpoint plumbing; `post_startup_inferior` is overridden as a protected hook. Integration: class boundary between generic ptrace target machinery and NetBSD-specific behavior. Risk/study note: most real behavior is in the `.c` file; this header mainly shows that NetBSD supports multi-process, dumpcore, and custom `info proc`.
