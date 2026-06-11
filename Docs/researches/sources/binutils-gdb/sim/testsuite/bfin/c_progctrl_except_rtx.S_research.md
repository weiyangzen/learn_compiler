# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_except_rtx.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_except_rtx.S`
Direct exception-return test. It manually installs `exception_handler` into EVT3, enters user mode, triggers illegal `.dd 0xFFFFFFFF` words, and has the handler advance `RETX` by four bytes so execution resumes after the faulting word. Integration role is exact `RTX`/`RETX` semantics under user-mode exceptions.
