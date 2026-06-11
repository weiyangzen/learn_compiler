# Research: sources/binutils-gdb/bfd/cpu-amdgcn.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-amdgcn.c`
Purpose: declares AMD GCN GPU architecture variants as a long `bfd_arch_info_type` chain. Important symbols: `bfd_amdgcn_arch` defaulting to `gfx900`, `arch_info_struct[]` covering concrete generations (`gfx904`..`gfx1250`) and generic classes (`gfx9-generic`, etc.). Dependencies/integration: standard BFD arch metadata only; selected when AMDGCN ELF backends are enabled. Risks/study notes: the list is data-heavy and version-sensitive, so keeping machine-name coverage aligned with assembler/backend support is the main upkeep risk.
