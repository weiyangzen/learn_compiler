# Research: sources/bpf-next/include/linux/regulator/mt6323-regulator.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/mt6323-regulator.h`
Purpose: enum-only ID namespace for MT6323 regulators. It lists bucks/LDOs and exposes `MT6323_MAX_REGULATOR`.

Study notes: the enum preserves some hardware numbering gaps (`VIO28 = 9`), which likely matters when indexing descriptor tables.
