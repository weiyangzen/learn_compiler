# Research: sources/binutils-gdb/bfd/cpu-arc.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-arc.c`
Purpose: defines ARC arch variants and fixes compatibility semantics for ARCv2/EM/HS. Important symbols: `bfd_arc_arch`, `arch_info_struct[]`, and custom `arc_compatible`, which overrides `bfd_default_compatible` to return stable “most feature-rich” answers for GDB. Dependencies/integration: default scan/fill, but compatibility is ARC-specific because several names share the same `mach`. Risks/study notes: the key detail is deterministic compatibility direction; without it, callers that compare both argument orders can mis-diagnose compatibility.
