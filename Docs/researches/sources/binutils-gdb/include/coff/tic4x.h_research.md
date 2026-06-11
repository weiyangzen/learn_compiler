# Research: sources/binutils-gdb/include/coff/tic4x.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/tic4x.h`
- Purpose and integration: thin TIC4X/TIC3X customization layer over `coff/ti.h`. It sets target id, octets-per-byte, banked howto offset, default COFF version, and target-machine selection based on `F_VERS`.
- Important symbols and risks: `TIC4X_TARGET_ID`, `HOWTO_BANK`, `TICOFF_TARGET_MACHINE_GET`, and `TICOFF_TARGET_MACHINE_SET`. Machine identity is inferred from a file-flag bit, so incorrect flag propagation will misclassify tic3x vs tic4x objects.
