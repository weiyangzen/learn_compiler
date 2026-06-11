# Research: sources/binutils-gdb/libdecnumber/dpd/decimal128.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal128.h`
- Purpose: public header for DPD `decimal128`.
- Important symbols/configuration: defines byte-structured `decimal128`, format constants, special top-byte encodings, and requires `DECNUMDIGITS>=34` if preconfigured.
- Dependencies/integration: includes `decNumber.h`, `decimal128Local.h`, and `decimal128Symbols.h`; exports string conversion, decNumber conversion, and canonicalization APIs.
- Risks/study notes: compile-time guard on `DECNUMDIGITS` prevents undersized `decNumber` stack objects in callers; local sign helpers are split into a separate header for compiler/runtime use.
