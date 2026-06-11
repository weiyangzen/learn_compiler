# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-zero-imm.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-zero-imm.s`
Purpose: compressed zero-immediate and hint behavior matrix. Symbols/config: `li/c.li`, `andi/c.andi`, zero `addi`, no-op self-addi, hint forms `c.addi/c.slli/c.srli/c.srai/c.slli64/...`. Integration role: validates when zero immediates remain real instructions versus compress into hints. Risks/study: comments explain intended compression decisions line by line.
