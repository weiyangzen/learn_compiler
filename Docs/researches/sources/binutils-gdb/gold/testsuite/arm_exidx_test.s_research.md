# Research: sources/binutils-gdb/gold/testsuite/arm_exidx_test.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_exidx_test.s`
ARM EHABI input that emits `.fnstart/.cantunwind/.fnend` in `.text.answer` and an empty function in `.text.empty`, then references `__exidx_start`/`__exidx_end(got)` from `.data`. It targets `.ARM.exidx/.ARM.extab` generation and symbol handling; study the empty function and GOT references as the interesting edge cases.
