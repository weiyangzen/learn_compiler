# Research: sources/bpf-next/include/linux/regulator/mt6358-regulator.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/mt6358-regulator.h`
Purpose: dual-chip ID namespace header covering both MT6358 and MT6366 regulators. It exports two separate enums and matching `*_MAX_REGULATOR` macros.

Risks/study notes: both chips live in one file but have different rail inventories; table code must choose the correct max and enum space.
