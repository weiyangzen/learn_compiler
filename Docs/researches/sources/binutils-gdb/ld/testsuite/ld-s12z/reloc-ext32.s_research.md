# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-ext32.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-ext32.s`
Purpose: raw-byte S12Z test for `R_S12Z_EXT32`. It places four zero operand bytes between `nop`s and relocates them against `foobar`. Integration role: validates 32-bit external relocation writes into a fixed byte span. Study note: the surrounding `nop`s help anchor offsets for objdump-based checks.
