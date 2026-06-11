# Research: sources/binutils-gdb/sim/testsuite/d10v/t-mvtc.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/d10v/t-mvtc.s`
Extensive control-register test: writes/reads `PSW`, `BPSW`, `DPSW`, `MOD_E`, and `MOD_S`, checking writable vs hardwired-zero bits. Important symbols are many `PSW_*` constants from `t-macros.i`; study note is that this is a strong ABI-definition test for special registers.
