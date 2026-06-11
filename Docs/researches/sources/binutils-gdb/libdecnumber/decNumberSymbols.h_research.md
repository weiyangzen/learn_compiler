# Research: sources/binutils-gdb/libdecnumber/decNumberSymbols.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decNumberSymbols.h`
- Purpose: symbol-namespace shim for libgcc builds.
- Important symbols/configuration: under `IN_LIBGCC2`, nearly every public `decNumber*` symbol is macro-renamed to `__decNumber*`; also renames internal shared symbol `d2utable`.
- Dependencies/integration: included by `decNumber.h`, so remapping happens at declaration and call sites consistently.
- Risks/study notes: this is ABI hygiene for mixed linking; missing inclusion symmetry between declaration and definition units would cause duplicate/mismatched symbols.
