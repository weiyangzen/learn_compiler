# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zilsd-zclsd.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zilsd-zclsd.s`
Purpose: positive coverage for `Zilsd/Zclsd` legal doubleword memory operations. Symbols/config: `target`; tests base `ld/sd`, compressed register forms, and stack-pointer forms across low and max-like offsets. Dependencies/integration: validates compressed register classes and offset encoding ranges. Risks/study: boundary choices (`136`, `504`) suggest encoded-range coverage, not just syntax smoke.
