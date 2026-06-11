# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-ext24.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-ext24.s`
Purpose: raw-byte relocation test for `R_S12Z_EXT24` on an encoded `jmp foobar` operand field. Important pieces are the manual opcode bytes, trailing `nop`, and relocation anchored at `here+1`. Integration role: checks 24-bit external relocation application. Risk: exact byte offset is the point of the test.
