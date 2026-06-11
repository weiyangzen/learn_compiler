# Research: sources/binutils-gdb/bfd/cpu-rs6000.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-rs6000.c`
Purpose: RS/6000 arch-family metadata with explicit compatibility toward common PowerPC. Important symbols: `rs6000_compatible`, `bfd_rs6000_arch`, and `arch_info_struct[]` for `rs1`, `rsc`, `rs2`. Dependencies/integration: mirrors the PPC side of the PPC/RS6000 relationship; when `mach == bfd_mach_rs6k`, it accepts the PowerPC common architecture. Risks/study notes: cross-family compatibility is asymmetric by design, so inspect both this file and `cpu-powerpc.c` when debugging PPC/RS6000 merges.
