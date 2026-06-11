# Research: sources/elfutils/tests/run-readelf-gdb_index.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-gdb_index.sh`
- Purpose: regression coverage for `readelf --debug-dump=gdb_index` across `.gdb_index` format versions 5, 7, and 9, plus a Fortran-produced v9 case.
- Important mechanics: validates CU/TU lists, address maps, symbol hash table entries, v7 symbol-kind annotations, and v9 shortcut table decoding including a “missing main info” case.
- Dependencies: `test-subr.sh`, four prebuilt fixtures, `readelf`; comments document generation via GCC/GDB/GDB-add-index/GFortran.
- Integration role: ensures elfutils understands several historical GDB index layouts and language-specific shortcut metadata, not just one modern producer.
- Risks: symbol slot numbers, CU numbering, and language/name shortcut rendering are format-sensitive and easy to break if parser assumptions change; coverage is still fixture-driven rather than semantic.
- Study notes: useful contrast between v5/v7 and v9: v9 adds `shortcut offset`, 1-based CU references in output, and richer symbol-kind reporting.
