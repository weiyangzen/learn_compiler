# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-infcall.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-infcall.c`
Purpose: validate `siginfo_t` during inferior function calls and self-signaling. It installs an `SA_SIGINFO` handler for `SIGUSR1`, asserts `siginfo->si_signo` and `si_pid == getpid()`, calls `callme()` as a likely infcall target, raises `SIGUSR1`, then sleeps. Study note: the pass/fail helpers are trivial because signal metadata is the real subject.
