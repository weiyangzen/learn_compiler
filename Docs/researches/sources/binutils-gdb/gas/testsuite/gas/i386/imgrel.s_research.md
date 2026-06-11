# Research: sources/binutils-gdb/gas/testsuite/gas/i386/imgrel.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/imgrel.s`
Purpose: tests PE/COFF-style `@rva` and `@imgrel` relocations in code and data. Important symbols/config: labels `Text`, `Data`, external `Xtrn`, `.rva` directives; integration role: validates assembler parsing and relocation emission for Windows image-relative expressions; risks/study notes: the paired `@rva`/`@imgrel` forms make this a good comparison case for backend-specific relocation semantics.
