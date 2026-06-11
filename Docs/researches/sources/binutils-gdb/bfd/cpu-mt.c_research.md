# Research: sources/binutils-gdb/bfd/cpu-mt.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-mt.c`
Purpose: MT/MS1/MS2 architecture family definition. Important symbols: `bfd_mt_arch` and `arch_info_struct[2]` for `ms1-003` and `ms2`. Dependencies/integration: standard BFD arch chain. Risks/study notes: unusual global `arch_info_struct` export without `static` means symbol visibility may be broader than necessary.
