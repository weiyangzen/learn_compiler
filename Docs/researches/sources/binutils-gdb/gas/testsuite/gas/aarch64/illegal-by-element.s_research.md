# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-by-element.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-by-element.s`
Macro-generated negative tests for by-element AdvSIMD forms, systematically feeding illegal high register numbers (`v16/v27/v31` as lane sources) and wrong operand shapes into many multiply/FMA families. It is valuable because the macros make the intended invalid pattern explicit and reusable.
