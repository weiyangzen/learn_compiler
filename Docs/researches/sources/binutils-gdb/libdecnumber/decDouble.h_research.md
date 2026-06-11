# Research: sources/binutils-gdb/libdecnumber/decDouble.h

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decDouble.h`
- Purpose: public API and type definition for IEEE 754 decimal64 values represented as `decDouble`.
- Important symbols/config: format constants `DECDOUBLE_Bytes=8`, `DECDOUBLE_Pmax=16`, exponent range `Emin=-383`/`Emax=384`, bias `398`, `DECDOUBLE_Declets=5`, derived `DECDOUBLE_Ehigh`; `union decDouble` exposes byte/short/word/optional 64-bit views.
- API surface: constructors/converters (`decDoubleFromString`, `decDoubleToString`, `decDoubleFromWider`, `decDoubleToWider`), arithmetic (`decDoubleAdd`, `decDoubleFMA`, `decDoubleQuantize`, etc.), predicates/classification (`decDoubleIsNaN`, `decDoubleClass`), and low-level coefficient/exponent accessors.
- Dependencies: `decContext.h`, `decQuad.h`, and `decDoubleSymbols.h`; macros at end assume `decimal64ToNumber`/`decimal64FromNumber` exist elsewhere.
- Integration role: canonical header clients include to manipulate decimal64 values without directly handling bit encoding; also acts as ABI contract for libdecnumber/libgcc consumers.
- Risks: union-based raw storage/viewing may be sensitive to endianness and aliasing assumptions handled elsewhere; the `decDoubleToNumber`/`FromNumber` macros hide a dependency on `decimal64` compatibility and can produce build surprises if those types/functions are not visible.
- Study notes: the API is split between value-level decimal64 operations and bridge functions to/from wider `decQuad`; the comment about macro-based decNumber conversions shows an intentional effort to avoid hard link-time dependency from this header alone.
