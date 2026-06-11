# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/symbols.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/symbols.s`
Purpose: multiple-global-alias fixture. Key symbols/config: `.data` section with globals `foo`, `foo1`, `foo2`, `foa`, `fob`, `bar` all pointing at the same word. Integration: tests symbol-table output for many names on one address. Risks/study: address aliasing is intentional and can expose sorting/stability issues.
