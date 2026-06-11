# Research: sources/binutils-gdb/include/som/lst.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/som/lst.h`
- Purpose: SOM library symbol table external layout definitions.
- Important symbols: `som_external_lst_header`, symbol record and SOM directory entry structs, plus library magic/version constants and flag bit positions.
- Dependencies: includes `clock.h`.
- Integration role: BFD can parse SOM archive/library metadata and exported/imported symbols using these exact field layouts.
- Risks/study notes: many macros define shifts but not masks, so extractor code must supply masking logic; names/qualifier offsets are opaque integers into string tables.
