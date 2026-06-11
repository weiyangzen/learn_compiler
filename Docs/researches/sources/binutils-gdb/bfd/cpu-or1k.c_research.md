# Research: sources/binutils-gdb/bfd/cpu-or1k.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-or1k.c`
Purpose: OpenRISC 1000 family definition with `or1k` and `or1knd` variants. Important symbols: `bfd_or1k_arch`, `bfd_or1knd_arch`. Dependencies/integration: standard arch chain. Risks/study notes: both `arch_name` and `printable_name` come from the same `PRINT` parameter, so naming is flatter than in most files.
