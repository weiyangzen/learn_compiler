# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/attribute-11.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/attribute-11.s`
Purpose: auto-generated privilege attribute regression when CSR instructions are used. Symbols/config: `.option arch, +zicsr`, `csrr a0, 0x0`. Integration role: ensures explicit CSR use forces priv-spec attribute emission even without manual `.attribute` directives. Risks/study: comment states the intended behavior clearly.
