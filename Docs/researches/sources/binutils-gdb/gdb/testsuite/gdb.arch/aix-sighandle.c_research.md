# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aix-sighandle.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aix-sighandle.c`
Purpose: AIX signal-handling/crash testcase. Important symbols: `sig_handle_aix`, `foo`, and `main`; `foo` installs a `SIGSEGV` handler then calls `strcpy` through an uninitialized `char *ptr`, intentionally faulting. Dependencies: libc `signal`, `strcpy`, `printf`. Integration role: gives GDB an inferior that faults after registering a handler, useful for signal-stop and handler behavior checks on AIX. Risks/study notes: the bug is deliberate UB; `ptr` is never initialized.
