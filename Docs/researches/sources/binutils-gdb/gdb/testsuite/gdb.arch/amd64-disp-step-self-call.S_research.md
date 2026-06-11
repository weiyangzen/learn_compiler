# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step-self-call.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step-self-call.S`
Purpose: assembly snippet for stepping over a call whose target is the same function. Important symbols: `test_call`, which does `call test_call` then `call unreachable`, plus `test_ret_end`. Dependencies: external `unreachable` from the C harness. Integration role: stresses displaced stepping for self-recursive call instructions. Risks/study notes: ordinary execution is intentionally pathological.
