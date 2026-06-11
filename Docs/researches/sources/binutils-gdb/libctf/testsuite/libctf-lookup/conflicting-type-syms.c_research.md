# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/conflicting-type-syms.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/conflicting-type-syms.c`
- Tests `ctf_arc_lookup_symbol_name()` across archive members, including per-symbol dict selection, “dict only” mode, nonexistent-symbol failure, and caching of reopened dict/type pairs.
- Uses `ctf_type_aname()` for human-readable confirmation. Risk/study: explicitly checks archive lookup cache identity, not just semantic equality.
