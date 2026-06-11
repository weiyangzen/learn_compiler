# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/save-bp-qualified.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/save-bp-qualified.cc`
Purpose: distinguishes qualified static member function names from global functions when saving/restoring breakpoints. Key symbols are `S::function()` and global `function()`, both called from `main`. Study note: name ambiguity is the whole payload.
