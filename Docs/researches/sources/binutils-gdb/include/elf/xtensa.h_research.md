# Research: sources/binutils-gdb/include/elf/xtensa.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/elf/xtensa.h`
Purpose: richer Xtensa ELF ABI surface for relocations, `e_flags`, dynamic tags, section naming, property-table layout, and helper APIs. Important symbols: large relocation enum including instruction-slot relocations, TLS/TLSDESC, diff/pdiff/ndiff forms; flags `EF_XTENSA_*`; property-table constants and `property_table_entry` describing `.xt.insn`, `.xt.lit`, `.xt.prop`; macros to encode/decode branch-target alignment and block alignment; extern helpers like `xtensa_property_section_name`, `xtensa_read_table_entries`, `xtensa_compute_fill_extra_space`, `xtensa_abi_choice`. Dependencies: `elf/reloc-macros.h` plus BFD types (`bfd_vma`, `flagword`, `bfd`, `asection`, `bool`) from surrounding headers. Integration role: not just relocation numbering, but linker/optimizer metadata for instruction transformation and literal placement. Risks/study notes: `SET_XTENSA_PROP_*` macros evaluate `flag` twice, noted in comments; property tables encode linker-optimization constraints, so dropping them can produce semantically wrong code.
