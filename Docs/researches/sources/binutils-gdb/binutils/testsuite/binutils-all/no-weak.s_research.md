# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/no-weak.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/no-weak.s`
Purpose: weak-symbol behavior fixture with and without default definitions. Key symbols/config: `weak_with_default_value` is both global and weak with a local `.nop` body; `weak_without_default_value` is weak and only referenced via address data. Integration: tests symbol-table output and relocation handling for undefined vs defined weak symbols. Risks/study: the second weak symbol resolves to itself in data, which is a common edge for linkers/strippers.
