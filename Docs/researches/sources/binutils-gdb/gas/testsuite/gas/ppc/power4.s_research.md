# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/power4.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/power4.s`
Purpose: POWER4-specific opcode and relocation coverage under 64-bit/XCOFF-like TOC usage. Symbols/config: data `.toc` with `.tc` entries, `lq/stq`, many `@toc/@got/@plt/@sectoff` reloc forms, CR masks, atomics, sync aliases. Integration role: combines opcode availability with 64-bit relocation syntax and TOC references. Risks/study: a compact reference for PPC64 TOC and relocation spellings.
