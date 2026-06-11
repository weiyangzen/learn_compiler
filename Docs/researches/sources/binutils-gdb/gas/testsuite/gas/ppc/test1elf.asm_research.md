# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/test1elf.asm

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/test1elf.asm`
Purpose: m4 template generating ELF32/ELF64 relocation-expression tests. Symbols/config: conditional `WORD`/`LDW`, optional `.toc` for ELF64, many `@l/@h/@ha/@higher/@highest` references, data labels `dsym*`, `usym*`, and relocative `.long/.llong` expressions. Integration role: single source of truth for generated `test1elf32.s` and `test1elf64.s`. Risks/study: good reference for templated multi-mode test generation.
