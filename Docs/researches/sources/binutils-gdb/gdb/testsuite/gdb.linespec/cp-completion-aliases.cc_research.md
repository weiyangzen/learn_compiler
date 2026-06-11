# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cp-completion-aliases.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cp-completion-aliases.cc`
C++ completion test mixing templates, typedef aliases (`int_magic_t`, `object_p`, `my_string_t`), overloads, and methods like `get_value`, `get_something`, and `grab_it`. It exists to ensure C++ linespec/completion can see through aliases without confusing overload sets; the main risk is ambiguity by design.
