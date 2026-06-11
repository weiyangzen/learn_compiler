# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/attribute-14.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/attribute-14.s`
Purpose: auto-generated privilege attribute regression when privileged instructions are used. Symbols/config: conditional `mret/sret/wfi/sfence.vma` under preprocessor symbols. Integration role: checks that privileged op usage implies priv-spec attributes. Risks/study: actual assembled subset depends on `ifdef` environment.
