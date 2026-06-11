# Research: sources/binutils-gdb/gas/config/te-pe.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-pe.h`
Base PE environment header: defines `TE_PE`, allows `@` inside labels via `LEX_AT`, enables `COFF_LONG_SECTION_NAMES`, and includes `obj-format.h`. This is a core Windows/COFF lexical and object-format selector. Risk is tokenizer behavior changing symbol recognition in subtle ways.
