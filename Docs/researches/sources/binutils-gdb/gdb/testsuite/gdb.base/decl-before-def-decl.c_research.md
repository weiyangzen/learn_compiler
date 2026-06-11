# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/decl-before-def-decl.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/decl-before-def-decl.c`
Purpose: declaration-before-definition test for arrays. Key symbols/config: `extern int a[];`, write to `a[0]`. Dependencies/integration: linked with `decl-before-def-def.c`. Risks/study notes: verifies debugger/type resolution across incomplete declaration then later definition.
