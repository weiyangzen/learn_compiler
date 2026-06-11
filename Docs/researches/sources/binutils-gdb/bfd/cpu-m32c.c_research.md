# Research: sources/binutils-gdb/bfd/cpu-m32c.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-m32c.c`
Purpose: defines M16C/M32C variants with custom scan behavior to prevent bare `"m32c"` from matching the M16C default. Important symbols: `m32c_scan`, `bfd_m32c_arch`, and secondary `arch_info_struct` for the real M32C. Dependencies/integration: uses `bfd_default_scan` as a fallback. Risks/study notes: this is a small but important correction to default scan semantics; without it, name resolution would prefer the wrong machine.
