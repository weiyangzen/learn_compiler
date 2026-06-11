# Research: sources/binutils-gdb/gold/testsuite/arm_exidx_test.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_exidx_test.sh`
Ensures the output has `.ARM.exidx` with link-order semantics, `.ARM.extab` as alloc-only progbits, and no dynamic relocations for `__exidx_start`/`__exidx_end`. It is a concise ABI check for ARM exception index metadata; failure would point to section-flag or dynamic-symbol mishandling.
