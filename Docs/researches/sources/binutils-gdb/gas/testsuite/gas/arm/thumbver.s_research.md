# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumbver.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumbver.s`
Checks that a `.symver`-exported alias of a Thumb function remains marked as Thumb by combining `.thumb_set`, `.symver`, `%function`, and `.thumb_func`. The integration concern is symbol metadata, not instruction behavior.
