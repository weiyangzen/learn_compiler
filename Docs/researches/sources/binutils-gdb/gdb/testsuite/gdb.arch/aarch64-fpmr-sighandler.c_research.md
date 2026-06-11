# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr-sighandler.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr-sighandler.c`
Purpose: verifies FPMR handling across signal delivery. Important symbols: `set_fpmr`, `handler(int)` resetting FPMR then `exit(0)`, and `main` that unblocks signals, installs `SIGILL`, seeds FPMR, and executes an illegal instruction; dependencies are signals plus the raw FPMR instruction encoding. Integration/risk/study: this targets debugger visibility of system-register state in signal frames; risks are architecture support and libc/kernel signal semantics.
