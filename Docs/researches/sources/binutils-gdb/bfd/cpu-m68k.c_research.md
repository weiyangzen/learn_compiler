# Research: sources/binutils-gdb/bfd/cpu-m68k.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-m68k.c`
Purpose: the richest m68k-family metadata file, covering classic 68k, CPU32, Fido, and many ColdFire ISA combinations, plus feature conversion and compatibility logic. Important symbols: `bfd_m68k_arch`, `arch_info_struct[]`, `m68k_arch_features[]`, `bit_count`, `bfd_m68k_mach_to_features`, `bfd_m68k_features_to_mach`, and `bfd_m68k_compatible`; it also depends on opcode feature bits from `opcode/m68k.h`. Dependencies/integration: used by backends/linkers to choose merged machines and to translate between feature masks and BFD machine IDs. Risks/study notes: `bfd_m68k_features_to_mach` appears to assign `superset` in both the “extra” and “missing” branches, leaving `subset` unused; even if intentional or latent, that is the first place to inspect when feature-to-machine mapping looks wrong.
