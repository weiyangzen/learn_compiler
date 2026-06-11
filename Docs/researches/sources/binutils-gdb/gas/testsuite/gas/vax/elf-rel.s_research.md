# Research: sources/binutils-gdb/gas/testsuite/gas/vax/elf-rel.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/vax/elf-rel.s`
Purpose: VAX ELF relocation coverage across data and text reloc kinds. Important symbols: `data_vax_{8,16,32}`, `text_vax_pc{8,16,32}`, `text_vax_plt32`, `text_vax_got32`; uses `b\``/`w\``/`l\`` relocation prefixes and addends. Dependencies/integration: validates backend relocation parsing/creation for absolute, PC-relative, PLT, and GOT references. Risks/study: dense relocation vocabulary sample; especially useful for ABI/tooling work.
