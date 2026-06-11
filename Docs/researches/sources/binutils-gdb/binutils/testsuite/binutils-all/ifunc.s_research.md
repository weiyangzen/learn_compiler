# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/ifunc.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/ifunc.s`
Purpose: indirect-function symbol fixture. Key symbols/config: real resolver body `resolve_local_foo`, global IFUNC `global_foo` via `.type %gnu_indirect_function` and `.set`, alias `resolve_global_foo`, and local IFUNC `local_foo`. Integration: tests symbol-table/reporting support for GNU IFUNC and aliases. Risks/study: no relocation sites call these symbols; the symbol types and alias graph are the whole test.
