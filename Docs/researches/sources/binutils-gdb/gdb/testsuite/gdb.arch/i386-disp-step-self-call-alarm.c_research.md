# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-disp-step-self-call-alarm.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-disp-step-self-call-alarm.c`
Purpose: C harness for displaced-stepping tests where `test_call` is defined in assembly and intentionally self-recursive. Key symbols are `setup_alarm`, `unreachable`, and external `test_call`; `alarm(300)` bounds hangs, and `unreachable` aborts if control returns unexpectedly. Dependencies are libc `alarm`/`abort`; integration is with the paired `.S` file to test GDB stepping over pathological `call` flow. Risk/study note: the alarm is the only escape from infinite recursion, so debugger behavior around async signals matters.
