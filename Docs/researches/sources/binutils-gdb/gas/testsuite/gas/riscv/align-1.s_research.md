# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/align-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/align-1.s`
Purpose: alignment directive behavior with `norvc`. Symbols/config: `.option norvc`, `.align 2`, then `.align 1`. Integration role: verifies alignment interpretation without compressed-instruction relaxation effects. Risks/study: directive semantics only.
