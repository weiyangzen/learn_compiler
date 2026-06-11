# Research: sources/binutils-gdb/bfd/cpu-arm.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-arm.c`
Purpose: main ARM arch metadata plus ARM-specific note-section handling, machine merging, and special-symbol recognition. Important symbols: `compatible`, `scan`, large `processors[]`, `bfd_arm_arch`, `bfd_arm_merge_machines`, `arm_check_note`, `bfd_arm_update_notes`, `bfd_arm_get_mach_from_notes`, `architectures[]`, and `bfd_is_arm_special_symbol_name`. Dependencies/integration: uses `libiberty`, `cpu-arm.h`, BFD section I/O (`bfd_get_section_by_name`, `bfd_malloc_and_get_section`, `bfd_set_section_contents`), and target note parsing for ELF/COFF ARM ports. Risks/study notes: note parsing is endian-aware and buffer-length-checked, but it only understands older architecture strings by design; newer ISA distinctions are expected to move to build attributes, not these notes.
