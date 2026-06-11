# Research: sources/binutils-gdb/libdecnumber/dpd/decimal128Symbols.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal128Symbols.h`
- Purpose: libgcc symbol remapping for DPD decimal128 support and shared DPD tables.
- Important symbols/configuration: renames `decimal128*`, `decDigitsFromDPD`, `decDigitsToDPD`, `COMBEXP`, `COMBMSD`; also undefines/redefines `DPD2BIN` and `BIN2DPD` to private names.
- Dependencies/integration: protects against collisions when both old `decimal*` and new `dec*` families are linked together.
- Risks/study notes: the table renames are especially important because the same lookup tables are shared across multiple decimal formats.
