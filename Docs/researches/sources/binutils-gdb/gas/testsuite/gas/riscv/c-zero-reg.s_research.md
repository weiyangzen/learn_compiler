# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-zero-reg.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-zero-reg.s`
Purpose: compressed zero-register hint behavior matrix. Symbols/config: `c.li/c.lui/c.slli/c.mv/c.add` on `x0`, then non-compressed counterparts. Integration role: distinguishes hint encodings from normal instruction forms when `x0` participates. Risks/study: comments explicitly note which should or should not compress.
