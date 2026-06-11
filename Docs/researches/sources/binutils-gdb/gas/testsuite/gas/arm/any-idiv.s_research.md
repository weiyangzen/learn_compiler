# Research: sources/binutils-gdb/gas/testsuite/gas/arm/any-idiv.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/any-idiv.s`
Purpose: generic Thumb `udiv` acceptance test. Important symbols/config: unified Thumb `udiv r0,r1,r2`. Dependencies: auto-enabling or instruction-selection for IDIV-capable targets. Integration role: small smoke test often used with target-matching harness. Risks/study: exact arch assumptions come from testsuite driver.
