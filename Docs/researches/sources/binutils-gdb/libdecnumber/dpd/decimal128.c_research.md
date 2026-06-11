# Research: sources/binutils-gdb/libdecnumber/dpd/decimal128.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal128.c`
- Purpose: implements DPD-encoded IEEE decimal128 conversions between `decimal128`, `decNumber`, and strings.
- Important symbols/configuration: `decimal128FromNumber` rounds/clamps via a temporary `decContext` if digits/exponent exceed format bounds; `decimal128ToNumber` decodes combination field, exponent continuation, and DPD coefficient; `decimal128ToString` manually formats without first materializing a full stringified `decNumber`.
- Dependencies/integration: depends on `decNumber.h`, `decNumberLocal.h`, `decimal128.h`, and shared externs from `decimal64.c` (`COMBEXP`, `COMBMSD`, `DPD2BIN`, `BIN2CHAR`, `decDigitsToDPD`, `decDigitsFromDPD`).
- Risks/study notes: endian-aware storage writes use `UBFROMUI`/`UBTOUI`; canonicalization is defined by round-tripping through `decNumber`; special values preserve NaN payload only when it fits; zero clamping and fold-down padding both raise `DEC_Clamped`.
