# Research: sources/bpf-next/include/linux/regulator/mt6397-regulator.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/mt6397-regulator.h`
Purpose: enum-only ID namespace for MT6397 regulators plus chip ID constants (`0x97`, `0x91`). The enum includes preserved hardware numbering (`VIO18 = 7`).

Study notes: likely used by probe code to branch on silicon version and build rail descriptor tables.
