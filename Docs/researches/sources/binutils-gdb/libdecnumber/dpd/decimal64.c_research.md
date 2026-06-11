# Research: sources/binutils-gdb/libdecnumber/dpd/decimal64.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal64.c`
- Purpose: DPD decimal64 implementation plus the shared DPD tables/helpers used by decimal32/64/128 and decSingle/Double/Quad code.
- Important symbols/configuration: `decimal64FromNumber`/`ToNumber` mirror the other formats; this file also defines `COMBEXP`, `COMBMSD`, `decDigitsToDPD`, and `decDigitsFromDPD`; conditionally includes `decDPD.h` tables based on `DECDPUN`.
- Dependencies/integration: central dependency point for all DPD-based format code; uses `decNumberLocal.h` macros and lookup tables heavily.
- Risks/study notes: `decDigitsToDPD` and `decDigitsFromDPD` are sensitive to `DECDPUN` and unit packing rules; `DECMAX754` is hardcoded to `34` because `decimal128.h` is intentionally not included here; fast paths assume specific unit sizes and no padding.
