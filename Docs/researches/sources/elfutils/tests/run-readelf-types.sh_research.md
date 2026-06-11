# Research: sources/elfutils/tests/run-readelf-types.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-types.sh`
Purpose: checks that `--debug-dump=info` implicitly includes `.debug_types` and that string dumping can coexist. Important configuration: a single golden output spans `.debug_info`, `.debug_str`, and `.debug_types`, including `ref_sig8` cross-unit type references. Dependencies are `readelf` and `testfile-debug-types`. Integration role: exercises DWARF4 type-unit traversal and integration with normal compile units. Risk/study note: this is a semantic reference test for type signatures and unit boundaries, not just formatting.
