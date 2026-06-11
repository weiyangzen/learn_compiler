# Research: sources/binutils-gdb/config/bootstrap-debug-lib.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-debug-lib.mk`
Purpose: verify target libraries built in stage3 would generate identical code with `-g0`.

Important symbols/configuration: `STAGE{1,2,3}_TFLAGS` variants using `-fcompare-debug` and `-g0`, `do-compare=compare-debug`. Dependencies: target library builds and compare-debug tooling. Integration role: focuses compare-debug validation on target libraries, not just host compiler objects. Risks/study notes: comments explain why `-g0` is used instead of toggling debug.
