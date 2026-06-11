# Research: sources/binutils-gdb/bfd/cpu-m68k.h

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-m68k.h`
Purpose: header exporting the m68k feature/machine conversion helpers. Important symbols: `bfd_m68k_mach_to_features`, `bfd_m68k_features_to_mach`. Dependencies/integration: included by m68k backends or tools that need machine-feature translation. Risks/study notes: callers rely on the feature table in `cpu-m68k.c`, so any new machine must update both sides.
