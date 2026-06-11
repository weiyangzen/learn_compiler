# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/ia64-sigill.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/ia64-sigill.c`
Purpose: complex Linux/IA-64-oriented signal/tracing regression that stops GDB itself, coordinates two worker TIDs, and waits for both to trap. Important symbols: `timed_mutex_lock`, `thread1_tid`/`thread2_tid` plumbing, `/proc` parsers `proc_string`/`proc_ulong`, `state_wait`, `cleanup`, optional IA-64 inline asm label. Integration role: verifies signal/breakpoint handling under tracer stop/resume and thread-specific traced-stop states. Risks: Linux `/proc` dependency, kernel state-string dependence, manual tracer control, and heavy architecture-specific assumptions.
