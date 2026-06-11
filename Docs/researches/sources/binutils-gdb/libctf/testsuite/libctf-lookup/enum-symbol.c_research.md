# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-symbol.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/enum-symbol.c`
- Uses `ctf_arc_lookup_symbol_name()` to find `primary1`, then iterates its enumerators with `ctf_enum_next()`, and finally validates lookup caching.
- This specifically tests enum traversal starting from a symbol’s type, not from a textual type name.
