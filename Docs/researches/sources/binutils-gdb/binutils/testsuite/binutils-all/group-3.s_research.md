# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/group-3.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/group-3.s`
Purpose: COMDAT group test where the group signature is symbol-like `foo3`. Key symbols/config: grouped sections `.text.foo3` and `.data.bar3`, symbols `foo3` and `bar3`. Integration: contrasts with group fixtures that use section-name signatures. Risks/study: useful for checking whether tools display the group owner/signature distinctly from contained sections.
