# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-obj.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-obj.c`
Purpose: capture `siginfo_t` fields into ordinary locals for debugger inspection. Like `siginfo-addr.c`, it faults on a `PROT_NONE` mapping, but the handler copies `si_errno`, `si_signo`, `si_code`, and `si_addr` into locals before `_exit(0)` at a marked breakpoint. Study note: local copies avoid macro/ABI access issues when GDB inspects the handler frame.
