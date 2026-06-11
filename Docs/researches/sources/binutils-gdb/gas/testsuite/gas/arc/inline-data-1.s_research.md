# Research: sources/binutils-gdb/gas/testsuite/gas/arc/inline-data-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/inline-data-1.s`
Purpose: inline data encoding sanity in `.text`. Important symbols/config: `.word 0xaabbccdd`, `.short 0xeeff`. Dependencies: endianness-sensitive data emitters and disassembly/data mapping. Integration role: confirms raw data survives in code sections. Risks/study: often paired with objdump output checks.
