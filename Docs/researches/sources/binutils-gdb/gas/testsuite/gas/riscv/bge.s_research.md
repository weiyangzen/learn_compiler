# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/bge.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/bge.s`
Purpose: branch alias coverage. Symbols/config: `bge`, alias `ble`, unsigned forms `bgeu`/`bleu` all self-targeting `foo`. Integration role: checks alias rewriting and branch operand ordering. Risks/study: `ble`/`bleu` are syntactic sugar over reversed `bge/bgeu`.
