# Research: sources/binutils-gdb/bfd/cpu-hppa.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-hppa.c`
Purpose: defines HPPA 1.0/1.1/2.0 narrow/wide architecture variants. Important symbols: `bfd_hppa_arch`, `bfd_hppa10_arch`, `bfd_hppa20_arch`, `bfd_hppa20w_arch`. Dependencies/integration: standard arch chain. Risks/study notes: 32-bit vs 64-bit distinction is encoded directly in `bits_per_word/address`, with no custom compatibility logic here.
