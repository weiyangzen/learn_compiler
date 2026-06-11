# Research: sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld-r.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld-r.c`
- Opens an `ld -r` style output and checks that both `foo` and `bar` remain available via variable lookup and by walking the data-object symtypetab.
- Exercises `ctf_lookup_variable()` and `ctf_symbol_next()`. Study note: this matches the serializer’s “don’t filter reported syms” behavior for partial-link artifacts.
