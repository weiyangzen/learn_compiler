# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-ext18.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-ext18.s`
Purpose: hand-coded S12Z relocation test for `R_S12Z_EXT18`. The instruction bytes are emitted manually, then `.reloc here+1,R_S12Z_EXT18,x` attaches a relocation into the operand field. Integration role: isolates relocation patching from assembler instruction parsing. Risk/study note: because bytes are raw, operand semantics must be inferred from comments only.
