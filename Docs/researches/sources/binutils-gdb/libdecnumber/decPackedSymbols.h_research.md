# Research: sources/binutils-gdb/libdecnumber/decPackedSymbols.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decPackedSymbols.h`
- Purpose: packed-decimal symbol remapping for libgcc builds.
- Important symbols/configuration: renames `decPackedFromNumber` and `decPackedToNumber` to `__decPacked*` when `IN_LIBGCC2` is set.
- Dependencies/integration: included by `decPacked.h`.
- Risks/study notes: minimal but necessary for coexistence with other decNumber-based libraries.
