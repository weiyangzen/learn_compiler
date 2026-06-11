# Research: sources/bpf-next/include/linux/swapfile.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swapfile.h`
- Purpose: small arch/generic interface around maximum swapfile sizing and migration-entry A/D-bit capability.
- Important symbols/config: `generic_max_swapfile_size()`, `arch_max_swapfile_size()`, global `swapfile_maximum_size`, and `swap_migration_ad_supported`.
- Dependencies/integration: consumed by swap encoding code (`swapops.h`) and swapfile activation logic.
- Risks/study notes: the exported globals imply runtime/arch variability; code that assumes all architectures support migration A/D-bit carry-over would be wrong.
