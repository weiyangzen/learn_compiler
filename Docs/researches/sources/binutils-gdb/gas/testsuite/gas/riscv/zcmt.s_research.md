# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcmt.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmt.s`
Purpose: positive acceptance test for valid `Zcmt` table jump forms. Symbols/config: `target`; uses low/high in-range immediates for `cm.jt` and `cm.jalt`. Dependencies/integration: depends on compressed-table-jump opcode support and unsigned immediate bounds. Risks/study: only range smoke test; not enough to expose relocation or label forms if those exist.
