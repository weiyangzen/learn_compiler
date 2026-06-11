# Research: sources/binutils-gdb/bfd/cpu-loongarch.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-loongarch.c`
Purpose: defines LoongArch64 default and LoongArch32 secondary entries. Important symbols: `bfd_loongarch_arch`, `bfd_loongarch32_arch`; comment notes the 64-bit machine number is intentionally larger to make LoongArch64 compatible with 32-bit under default comparison. Dependencies/integration: standard arch metadata. Risks/study notes: printable names use capitalized `"Loongarch32/64"` while architecture names are lowercase, so string matching behavior deserves attention.
