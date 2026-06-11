# Research: sources/binutils-gdb/libdecnumber/dpd/decimal64Symbols.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal64Symbols.h`
- Purpose: namespace remapping for DPD decimal64 and shared helper tables.
- Important symbols/configuration: renames `decimal64*`, `decDigitsFromDPD`, `decDigitsToDPD`, `COMBEXP`, `COMBMSD`, `DPD2BIN`, and `BIN2DPD`.
- Dependencies/integration: included by `decimal64.h`; also indirectly protects the helper definitions in `decimal64.c`.
- Risks/study notes: collisions would otherwise be likely because this file owns shared DPD symbols.
