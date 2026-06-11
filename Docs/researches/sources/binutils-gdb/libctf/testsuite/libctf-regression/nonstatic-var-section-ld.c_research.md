# Research: sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/nonstatic-var-section-ld.c`
- Same core checks as the `ld -r` test, but for a full link: static `foo` should remain a variable, while nonstatic `bar` should live in the data-object section and not the variable section.
- This is a direct behavioral regression test for symtypetab/variable migration rules during final-link serialization.
