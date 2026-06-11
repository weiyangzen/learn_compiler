# Research: sources/binutils-gdb/gas/testsuite/gas/arm/bl-local-2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/bl-local-2.s`
Purpose: local interworking call relocation test across ARM/Thumb sections. Important symbols/config: ARM `myfunction`, Thumb `caller`, Thumb `mythumbfunction`, ARM `armcaller`, multiple `bl` sites. Dependencies: interworking relocation selection and `.thumb_func` metadata. Integration role: validates local calls across state boundaries. Risks/study: function type annotations drive relocation behavior.
