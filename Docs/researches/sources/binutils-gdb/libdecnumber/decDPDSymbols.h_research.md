# Research: sources/binutils-gdb/libdecnumber/decDPDSymbols.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decDPDSymbols.h`
- Purpose: libgcc symbol-renaming header for the DPD conversion tables.
- Important symbols/config: under `IN_LIBGCC2`, table names such as `BCD2DPD`, `BIN2CHAR`, `DPD2BINM` are macro-mapped to `__dec...` internals.
- Dependencies: preprocessor-only; consumed by `decDPD.h`.
- Integration role: ensures large global lookup tables have toolchain-private symbol names when built as part of libgcc.
- Risks: only listed tables are renamed; if a new table is added to `decDPD.h` without updating this file, libgcc symbol policy becomes inconsistent.
- Study notes: unlike `decContextSymbols.h`, this file remaps data symbols, not functions.
