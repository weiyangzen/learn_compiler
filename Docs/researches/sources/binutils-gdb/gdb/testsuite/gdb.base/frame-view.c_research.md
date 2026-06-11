# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/frame-view.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/frame-view.c`
Purpose: threaded call-chain program paired with Python pretty printers that evaluate inferior functions while formatting arguments. Key symbols/config: `struct type_1/type_2`, `called_from_pretty_printer()`, `foo`/`bar`/`baz`, worker thread invoking chain, `pthread_join`. Dependencies/integration: paired with `frame-view.py`; pretty printers call back into the inferior via `gdb.parse_and_eval`. Risks/study notes: this intentionally stresses re-entrancy/selected-frame stability during pretty printing.
