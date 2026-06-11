# Research: sources/binutils-gdb/bfd/cpu-arm.h

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-arm.h`
Purpose: public ARM helper declarations and mapping-symbol type masks. Important symbols: prototypes for `bfd_arm_merge_machines`, `bfd_arm_update_notes`, `bfd_arm_get_mach_from_notes`, and symbol-type masks `BFD_ARM_SPECIAL_SYM_TYPE_*`. Dependencies/integration: included by ARM backends and consumers that inspect ARM ELF mapping/tag symbols or note sections. Risks/study notes: the API exposes note-section mutation/parsing directly, so callers must provide the correct section name and writable BFD when updating.
