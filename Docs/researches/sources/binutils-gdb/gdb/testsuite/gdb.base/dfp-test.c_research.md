# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dfp-test.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dfp-test.c`
Purpose: comprehensive decimal floating-point test corpus for value printing, calling convention, argument save areas, and type queries. Key symbols/config: many `_Decimal32/_64/_128` globals, typedef chains, struct `decstruct`, helper functions `arg0_*`, `decimal_*` validators, `DELTA` tolerances, main initializing finite and non-finite values via builtins. Dependencies/integration: compiler/runtime support for decimal floating point and related builtins is required. Risks/study notes: ABI-sensitive across architectures; many validator functions are designed for debugger-invoked calls rather than ordinary program flow.
