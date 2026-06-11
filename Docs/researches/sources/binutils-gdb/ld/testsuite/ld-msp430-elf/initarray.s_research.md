# Research: sources/binutils-gdb/ld/testsuite/ld-msp430-elf/initarray.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/initarray.s`
Defines `.preinit_array`, `.init_array`, `.fini_array` entries and a `main` that loads their start symbols and calls them. Role is validating linker synthesis/order of array start symbols on MSP430. Risk: calling raw section contents as function pointers.
