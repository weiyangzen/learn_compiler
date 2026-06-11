# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/labeldiffs.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/labeldiffs.s`
Tests label-difference expressions by exporting `icode` and `szicode`, then emitting `.word ic_argv1-icode`, `.word ic_path-icode`, and `.word szicode-icode` around large `.blockz` buffers. The integration role is relocation/arithmetic correctness for symbol differences within one assembly unit; risk is that width/truncation or section-base rules could silently produce bad constants. Study note: the comments describe the intended pointer-table layout, so the `.word` values are the real point of the file.
