# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/foll-vfork.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/foll-vfork.c`
Purpose: `vfork` follow test where child `exec`s a sibling program. Key symbols/config: `vfork()` marker, child path rewrite from `foll-vfork` to `vforked-prog`, `execlp`, parent volatile string. Dependencies/integration: relies on executable naming convention and `vforked-prog` presence. Risks/study notes: like other self-path rewrite tests, string math is brittle but deterministic under harness-controlled filenames.
