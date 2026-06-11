# Research: sources/binutils-gdb/gdbsupport/string-set.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/string-set.h`
Purpose: string interning set that returns stable `const char*` pointers for deduplicated strings.

Key symbols: `gdb::string_set`, overloads of `insert`; internal `local_string` owning `unique_xmalloc_ptr<char>`, transparent `str_eq` and `str_hash`; backing `gdb::unordered_set`.

Dependencies/integration: depends on `gdbsupport/unordered_set.h`, `std::string_view`, and `ankerl::unordered_dense` hashing.

Risks/study notes: avoids `std::string` specifically to prevent small-string-optimization relocation from invalidating stored pointers; pointer lifetime is tied to the set object.
