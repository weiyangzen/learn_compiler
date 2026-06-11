# Research: sources/binutils-gdb/ld/testsuite/ld-spu/ovl.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-spu/ovl.s`
SPU overlay-call test using special sections `.ov_a1` and `.ov_a2`. `_start` calls functions across overlay regions; helper functions use both direct branches and address materialization via `ila`/`ilhu`/`iohl`. Integration checks overlay handling, cross-overlay calls, and special `_SPUEAR_`-style addressing assumptions. Risk/study: section names themselves are the configuration surface for overlay-aware linker logic.
