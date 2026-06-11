# Research: sources/binutils-gdb/bfd/cpu-ip2k.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-ip2k.c`
Purpose: registers `ip2022ext` default and `ip2022` non-extended variants. Important symbols: `bfd_ip2k_arch`, `bfd_ip2k_nonext_arch`. Dependencies/integration: standard arch chain only. Risks/study notes: address size is 16 bits while word size is 32, so relocation/format code must not assume they track.
