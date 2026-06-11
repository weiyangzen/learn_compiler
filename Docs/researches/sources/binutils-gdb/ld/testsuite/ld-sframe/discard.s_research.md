# Research: sources/binutils-gdb/ld/testsuite/ld-sframe/discard.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sframe/discard.s`
Purpose: tests `.cfi_sections .sframe` emission and later discard behavior. `foo` has a simple CFI frame, and `_start` stores the address of `foo`. Integration role: ensures SFrame sections can be present in input and removed or handled correctly by the linker. Risk: symbol reference to `foo` keeps text live while unwind metadata handling is tested separately.
