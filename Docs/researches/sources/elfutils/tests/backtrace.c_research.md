# Research: sources/elfutils/tests/backtrace.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/backtrace.c`
Purpose: Linux-focused unwinding test driver that attaches to a traced process/thread set, dumps modules and frames, and asserts a specific call-stack shape around signal delivery. Important symbols: `callback_verify`, `frame_callback`, `thread_callback`, `exec_dump`, `pid_to_dwfl`, `report_pid`, plus the disabled `RAISE_JMP_PATCHING` path that can ptrace-edit RIP to the `jmp` symbol. Dependencies/integration: `libdwfl`, `ptrace`, `/proc`, `argp`, ELF header inspection, and a companion executable passed via `--backtrace-exec`; risk is high platform/compiler sensitivity, with several frame-number adjustments explicitly compensating for libc, signal trampoline, and unwinder variation. Study note: this is a good map of how elfutils tests live-process unwinding robustness rather than just API success.
