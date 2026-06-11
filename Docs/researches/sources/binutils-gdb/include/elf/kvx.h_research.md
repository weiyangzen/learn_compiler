# Research: sources/binutils-gdb/include/elf/kvx.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/kvx.h`
Purpose: KVX relocation header covering absolute, many split PC-relative/immediate/GOT/GOTOFF forms, dynamic relocations, and full TLS relocation families. Important symbols are the large `R_KVX_*` enum with patterned low/up/ex suffixes for 37/43/64-bit encodings and the inclusion of `kvx_elfids.h` for machine-ID bits. Dependencies/integration: includes `elf/reloc-macros.h` and then `kvx_elfids.h`; this file is the relocation-facing half of KVX ELF ABI definition. Risks/study notes: relocations are heavily field-structured, so suffix parsing matters; target identity is not complete without the companion `kvx_elfids.h`.
