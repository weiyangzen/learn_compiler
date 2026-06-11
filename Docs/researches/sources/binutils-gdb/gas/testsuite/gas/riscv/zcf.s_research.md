# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcf.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcf.s`
Purpose: positive coverage for `Zcf` compressed single-precision load/store forms on RV32. Symbols/config: `target`; comment documents RV32-only intent, then tests `flw`/`fsw` against `c.flw`, `c.flwsp`, `c.fsw`, `c.fswsp`. Dependencies/integration: depends on RV32 arch selection plus F and Zcf support. Risks/study: concise acceptance test; architecture-width gating is the main thing to verify around it.
