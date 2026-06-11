# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/goodbye.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/goodbye.c`
Longer single-thread program with globals and several named functions, intended for multi-inferior symbol/function disambiguation. Key symbols are globals `gglob`, `glob`, mutators `mailand`, `goodbye`, `verylongfun`, arithmetic `foo`, and exported `commonfun`; `main` calls them in sequence without returning explicitly. No dependencies. Study point is abundant line coverage and a shared symbol name `commonfun` likely paired with another binary.
