# Research: sources/binutils-gdb/libdecnumber/dpd/decimal64.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal64.h`
- Purpose: public header for DPD `decimal64`.
- Important symbols/configuration: defines 8-byte `decimal64`, precision `16`, exponent range `[-383,384]`, bias `398`, and `DECNUMDIGITS>=16` safety check.
- Dependencies/integration: includes `decNumber.h` and `decimal64Symbols.h`; public API matches decimal32/128 shape.
- Risks/study notes: like sibling headers, compile-time digit-capacity checks matter because conversions materialize `decNumber` temporaries.
