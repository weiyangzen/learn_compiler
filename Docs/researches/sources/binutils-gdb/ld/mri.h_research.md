# Research: sources/binutils-gdb/ld/mri.h

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/mri.h`
- Purpose: declaration header for MRI-script translation helpers.
- Important symbols: exports MRI command handlers like `mri_output_section`, `mri_only_load`, `mri_base`, `mri_order`, `mri_alias`, `mri_public`, `mri_draw_tree`.
- Integration role: parser actions for MRI grammar call into these functions to accumulate and materialize the equivalent standard linker-script tree.
- Study notes: thin façade over the static-state implementation in `mri.c`; understanding behavior requires reading `mri_draw_tree()` and the list-merging helpers.
