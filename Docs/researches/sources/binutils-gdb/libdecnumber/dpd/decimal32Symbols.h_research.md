# Research: sources/binutils-gdb/libdecnumber/dpd/decimal32Symbols.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal32Symbols.h`
- Purpose: namespace remapping for DPD decimal32 and shared DPD helpers.
- Important symbols/configuration: renames `decimal32*`, `decDigitsFromDPD`, `decDigitsToDPD`, `COMBEXP`, `COMBMSD`, and shared DPD tables.
- Dependencies/integration: mirrors the decimal64/128 symbol strategy.
- Risks/study notes: required when combining multiple decimal implementations in libgcc-linked binaries.
