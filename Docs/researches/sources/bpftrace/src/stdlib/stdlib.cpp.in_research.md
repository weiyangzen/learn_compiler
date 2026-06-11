# Research: sources/bpftrace/src/stdlib/stdlib.cpp.in

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/stdlib.cpp.in`
Purpose: template for generating the compiled-in stdlib asset registry. Important symbols: `Stdlib::c_files`, `Stdlib::bt_files`, `Stdlib::macro_to_file`, plus helper `make_view`. Dependencies: generated substitutions `${STDLIB_INCLUDES}`, `${STDLIB_C_FILES}`, `${STDLIB_BT_FILES}`, `${STDLIB_MACROS}` and `stdlib/stdlib.h`. Integration role: build-time code generation turns embedded source files/macros into C++ maps accessible from bpftrace. Risks/study notes: the file is only valid after template expansion; lifetime of `string_view` values depends on generated static storage from included byte arrays.
