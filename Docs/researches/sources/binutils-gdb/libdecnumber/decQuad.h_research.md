# Research: sources/binutils-gdb/libdecnumber/decQuad.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decQuad.h`
- Purpose: public ABI for IEEE 754 decimal128-style `decQuad`.
- Important symbols/configuration: defines `decQuad` union view over 16 bytes/words/optional 64-bit lanes; publishes format constants (`DECQUAD_Pmax=34`, exponent range, bias, declet count) and many operations/conversions.
- Dependencies/integration: includes `decContext.h` and `decQuadSymbols.h`; conversion macros `decQuadToNumber`/`decQuadFromNumber` delegate to `decimal128*` APIs via cast, without including `decimal128.h`.
- Risks/study notes: header assumes `DECUSE64` may already be configured for `uint64_t` lane access; the decNumber conversion macros avoid a hard dependency but require compatible `decimal128` declarations/types in the including translation unit.
