# Research: sources/binutils-gdb/libdecnumber/decDPD.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decDPD.h`
- Purpose: provides precomputed lookup tables for decimal digit conversions between BCD, binary, character, and Densely Packed Decimal encodings.
- Important symbols/config: table families `BCD2DPD`, `BIN2DPD`, `DPD2BCD`, `DPD2BIN`, `DPD2BINK`, `DPD2BINM`, `BIN2CHAR`, `BIN2BCD8`, `DPD2BCD8`; each is emitted only when its `DEC_*` selector macro is defined to `1`.
- Configuration model: inclusion is opt-in per table (`#define DEC_BCD2DPD 1` before including) to limit object size; generated once per table via include guards like `DECBCD2DPD`.
- Dependencies: `decDPDSymbols.h`; standard integer typedefs must already be available in includers.
- Integration role: core binary-tooling/performance infrastructure for fixed-format decimal packing/unpacking; likely used by decimal32/64/128 encode/decode codepaths to avoid bit-by-bit conversion.
- Risks: huge static data footprint if many tables are enabled; correctness fully depends on generator output because the file is auto-generated and not human-reviewable in practice; inclusion order matters because selector macros must be set before include.
- Study notes: `BIN2CHAR`/`BIN2BCD8` store a length byte plus three digits, optimized for fixed-width moves; `DPD2BINK` and `DPD2BINM` pre-scale decoded values by `1000` and `1E+6`, hinting at multi-declet assembly logic elsewhere.
