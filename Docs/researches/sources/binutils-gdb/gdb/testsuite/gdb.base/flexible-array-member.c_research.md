# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/flexible-array-member.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/flexible-array-member.c`
Purpose: tests debugger support for C flexible array members and GCC zero-length array extensions. Key symbols/config: `struct no_size`, `struct zero_size`, `struct zero_size_only`, globals `ns/zs/zso`, `break_here()`, heap allocations sized for 3 trailing ints each. Dependencies/integration: `malloc`. Risks/study notes: combines standard FAMs and nonstandard zero-length arrays so debugger rendering may differ by language mode.
