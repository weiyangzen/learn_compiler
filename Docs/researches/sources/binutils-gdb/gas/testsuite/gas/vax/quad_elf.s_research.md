# Research: sources/binutils-gdb/gas/testsuite/gas/vax/quad_elf.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/vax/quad_elf.s`
Purpose: ELF-syntax counterpart to `quad.s`. Important symbols: `movq $0xaabbccdd12345678,%r0`. Dependencies/integration: distinguishes backend/parser behavior for `%` register style. Risks/study: compare directly against `quad.s` when tracing syntax-mode differences.
