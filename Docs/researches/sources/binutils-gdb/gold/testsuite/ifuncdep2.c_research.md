# Research: sources/binutils-gdb/gold/testsuite/ifuncdep2.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncdep2.c`
Purpose: defines three STT_GNU_IFUNC symbols with differing resolver selection orders. Key symbols are hidden `global = -1`, static targets `one/minus_one/zero`, and resolver functions exported as `foo1`, `foo2`, `foo3` via `.type ... %gnu_indirect_function`; integration is multi-IFUNC resolution coverage. Risk/study: symbol identity depends on `__asm__` renaming, so edits must preserve exported names.
