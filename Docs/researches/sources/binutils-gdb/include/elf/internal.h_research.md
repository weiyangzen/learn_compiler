# Research: sources/binutils-gdb/include/elf/internal.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/internal.h`
Purpose: defines BFD’s in-memory ELF structures and segment/section membership macros, intentionally distinct from on-disk layout. Important symbols include redefined negative `SHN_*` sentinels, `Elf_Internal_*` structs for headers/sections/symbols/notes/relocs/dynamic/versioning, `elf_segment_map`, and the `ELF_TBSS_SPECIAL`, `ELF_SECTION_SIZE`, `ELF_SECTION_IN_SEGMENT_*` macros. Dependencies/integration: depends on BFD host types (`bfd_vma`, `bfd_size_type`, `file_ptr`, `asection`, `bfd`) and common ELF constants; it is the bridge target backends manipulate after parsing `external.h`. Risks/study notes: the section-in-segment macros encode a lot of subtle loader/linker policy, especially around TLS `SHT_NOBITS`, zero-sized sections, and PT_* special cases.
