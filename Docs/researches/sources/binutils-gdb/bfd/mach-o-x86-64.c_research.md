# Research: sources/binutils-gdb/bfd/mach-o-x86-64.c

Source group: `group-000141-bd653653d698`
Grouped report: `Docs/researches/groups/group-000141-bd653653d698_research.md`

## `sources/binutils-gdb/bfd/mach-o-x86-64.c`
- Purpose: Mach-O x86-64 backend, including object/core setup, relocation decode/encode, and a small amount of target-specific section-policy logic.
- Important symbols/configuration: `bfd_mach_o_x86_64_object_p`, `bfd_mach_o_x86_64_core_p`, `bfd_mach_o_x86_64_mkobject` set 64-bit Mach-O header fields (`MH_MAGIC_64`, subtype with `LIB64`, version `2`); `x86_64_howto_table[]`; `bfd_mach_o_x86_64_canonicalize_one_reloc` validates/decodes non-scattered x86-64 relocations; `bfd_mach_o_x86_64_swap_reloc_out` serializes them back; `bfd_mach_o_section_type_valid_for_x86_64` rejects some section types; `mach_o_x86_64_segsec_names_xlat` bumps `.eh_frame` alignment/attributes.
- Dependencies: x86-64 Mach-O constants from `mach-o/x86-64.h`, generic Mach-O helpers, generic linker hooks inherited through `mach-o-target.c`.
- Integration role: target-specific relocation and section-policy layer for 64-bit x86 Mach-O; unlike ARM64, it supports relocation output as well as input decode.
- Risks: no scattered reloc support by design; relocation output again assumes symbol indexes/section indexes are already prepared; the section-type filter is restrictive and may reject inputs using pointer/stub section types that other Mach-O producers emit.
- Study notes: compare with `mach-o-i386.c` to see the shift from older scattered-reloc-heavy formats to x86-64’s stricter non-scattered model. The `.eh_frame` translation table is also a concrete example of target-specific section-policy adjustment.
