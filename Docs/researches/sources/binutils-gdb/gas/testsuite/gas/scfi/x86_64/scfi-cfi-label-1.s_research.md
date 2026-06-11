# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfi-label-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfi-label-1.s`
Purpose: positive testcase for `.cfi_label` directives inside a function. Symbols/config: global `cfi1`, local `cfi2`, `.Lcfi3`; stack adjustment at end. Dependencies/integration: assembler should emit/track CFI labels without confusing function state. Risks/study: useful for tooling consuming fine-grained unwind markers.
