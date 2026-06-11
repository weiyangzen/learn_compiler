# Research: sources/binutils-gdb/gas/testsuite/gas/arm/got_prel.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/got_prel.s`
Purpose: GOT_PREL relocation test in Thumb PIC code. Important symbols/config: `.text.foo`, function `foo`, local label `.LPIC0`, data word `i(GOT_PREL)+(.-(.LPIC0+4))`. Dependencies: GOT_PREL relocation syntax and literal-pool arithmetic. Integration role: linker-facing PIC regression. Risks/study: relocation expression inside `.word` is the key item.
