# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-dos-drive.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-dos-drive.S`
Purpose is to test filename parsing with a DOS-style drive prefix in `DW_AT_name` (`"z:file.c"`). The only real code range is `pc_start`..`pc_end`, while the debug model is a single CU plus one `func` subprogram DIE. Integration is as a parser edge-case for path normalization and source lookup. Risk is low semantically but high format sensitivity: a debugger that treats `:` naively may mis-handle the file name.
