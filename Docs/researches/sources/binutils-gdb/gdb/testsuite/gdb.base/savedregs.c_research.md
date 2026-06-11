# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/savedregs.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/savedregs.c`
Purpose: saved-register and signal/unwind test. `caller` and `callee` compute from many arguments to force register use, `thrower` triggers SIGSEGV or arch-specific SIGILL, `catcher` sets volatile `done`, and `main` installs handlers before faulting. Risk/study note: architecture-specific illegal-instruction encoding and signal delivery make portability uneven by design.
