# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step-self-call-alarm.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step-self-call-alarm.c`
Purpose: C harness for the self-call displaced-stepping testcase, with a long alarm to prevent hangs. Important symbols: external `test_call`, `setup_alarm`, `unreachable`, and `main`; `unreachable` aborts if control returns unexpectedly. Dependencies: companion assembly file and libc `alarm`/`abort`. Integration role: wraps the recursive asm snippet in a normal process entry point. Risks/study notes: without debugger intervention, `test_call` would recurse indefinitely until the alarm or a crash.
