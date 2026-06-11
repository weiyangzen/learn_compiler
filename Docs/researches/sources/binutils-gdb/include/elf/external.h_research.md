# Research: sources/binutils-gdb/include/elf/external.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/external.h`
Purpose: defines on-disk ELF structure layouts as byte arrays, plus note-offset helpers and size-independent external version/syminfo/auxv structs. Important symbols include `Elf32_External_*`/`Elf64_External_*` structs for headers, sections, symbols, relocs, dyn entries, versioning, notes, and `ELF_ALIGN_UP`, `ELF_NOTE_DESC_OFFSET`, `ELF_NOTE_NEXT_OFFSET`. Dependencies/integration: assumes `elf/common.h` constants and BFD scalar types like `bfd_vma`, `ATTRIBUTE_PACKED`, `offsetof`; this is the serialization contract between raw bytes and BFD’s internal structs. Risks/study notes: fields are byte arrays by design, so endianness/packing conversion must always happen elsewhere; code that casts raw file data directly to host integers would be incorrect.
