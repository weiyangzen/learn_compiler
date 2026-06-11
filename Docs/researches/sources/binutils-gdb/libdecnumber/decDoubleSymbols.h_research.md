# Research: sources/binutils-gdb/libdecnumber/decDoubleSymbols.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decDoubleSymbols.h`
- Purpose: libgcc symbol-renaming header for the `decDouble` API.
- Important symbols/config: under `IN_LIBGCC2`, nearly every exported `decDouble*` function is macro-mapped to an internal `__decDouble*` name.
- Dependencies: preprocessor-only; included by `decDouble.h`.
- Integration role: keeps the public source-level API stable while allowing libgcc to export/internalize prefixed symbols.
- Risks: `decDoubleFromPackedChecked` is declared in `decDouble.h` but not remapped here, which stands out as a possible omission or intentional non-libgcc export difference.
- Study notes: compare this file against `decDouble.h` when auditing ABI completeness.
