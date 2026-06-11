# Research: sources/binutils-gdb/include/hp-symtab.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/hp-symtab.h`
Purpose: reverse-engineered definitions for HP SOM debug symbol tables used by GDB to read native HP compiler output. Important symbols: many enums for languages, primitive types, DNTT entry kinds, SLT entry kinds, PXDB/DOC header versions; numerous packed structs describing type/scope/variable/function/class/template records in `$GNTT`, `$LNTT`, `$SLT`, `$VT`; quick-lookup table entries after PXDB postprocessing. Dependencies: external types like `CORE_ADDR` and C bitfield layout assumptions. Integration role: binary-format decoding contract for legacy HP debug info, spanning raw symbol entries and postprocessed indices. Risks/study notes: this header is ABI- and layout-critical, heavily reliant on compiler bitfield packing and word sizes; many comments admit partial reverse engineering and unsupported record kinds, so consumers should treat undocumented fields conservatively.
