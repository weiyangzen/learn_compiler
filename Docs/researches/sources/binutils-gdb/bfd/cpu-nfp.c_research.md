# Research: sources/binutils-gdb/bfd/cpu-nfp.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-nfp.c`
Purpose: NFP family definition with strict exact-machine compatibility. Important symbols: `bfd_nfp_compatible`, `bfd_nfp_arch` (`NFP-6xxx`), and secondary `arch_info_struct` (`NFP-32xx`). Dependencies/integration: standard chain, but comparison differs from default by requiring exact `mach` equality. Risks/study notes: unlike many families, there is no “default can morph” logic here, so mixed-generation links are rejected early.
