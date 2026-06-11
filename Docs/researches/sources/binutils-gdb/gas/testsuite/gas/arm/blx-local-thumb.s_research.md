# Research: sources/binutils-gdb/gas/testsuite/gas/arm/blx-local-thumb.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-local-thumb.s`
Purpose: Thumb-side local interworking branch/call test. Important symbols/config: `blx`/`bl` to local Thumb/ARM and undefined symbols, with local branches inside Thumb function. Dependencies: Thumb interworking relocation selection and no-reloc local short branches. Integration role: detailed local-vs-external state-switch regression. Risks/study: comments note which branches should emit no relocs.
