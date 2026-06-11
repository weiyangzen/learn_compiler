# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/eh_return.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/eh_return.c`
Purpose: architecture-sensitive test for `__builtin_eh_return`, stack alignment, and nonlocal control transfer. Key symbols/config: globals `val/test/failed`, helpers `eh0`, `eh1`, `eh2a`, `eh2`, `continuation`, `fail`, `do_test1/2`, recursive `main` state machine. Dependencies/integration: compiler support for `__builtin_eh_return` and ABI-specific exception-return sequences. Risks/study notes: very target/compiler dependent; control flow re-enters `main` via continuation rather than normal returns.
