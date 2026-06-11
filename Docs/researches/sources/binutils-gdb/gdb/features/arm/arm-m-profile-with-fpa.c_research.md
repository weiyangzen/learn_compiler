# Research: sources/binutils-gdb/gdb/features/arm/arm-m-profile-with-fpa.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile-with-fpa.c`
Purpose: generated builder for ARM M-profile core layout that preserves unused FPA slots. Important symbols/config: core `r0`-`pc`, nine unnamed placeholder registers matching old FPA space, then `xpsr`. Dependencies/integration: compatibility variant used where packet numbering must reserve the classic FPA gap even though registers are unused. Risks/study: unnamed slack regs are intentional ABI padding; deleting them would renumber `xpsr`.
