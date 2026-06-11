# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/reloc64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/reloc64.s`
Purpose: exhaustive x32 relocation matrix for code and data, with macros marking “bad” and “ill” cases. Important symbols/config: macros `bad` and `ill`, many relocation suffixes (`@got`, `@gotpcrel`, `@plt`, TLS forms, GOT/PCREL/GOTOFF), width-varied `.long/.slong/.word/.byte/.quad`; integration role: major relocation conformance test for x32-mode expression handling; risks/study notes: the comments explicitly distinguish unimplemented/inconsistently handled cases from truly invalid ones, which matters when interpreting expected outputs.
