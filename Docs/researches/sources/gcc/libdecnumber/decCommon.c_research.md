# Research: sources/gcc/libdecnumber/decCommon.c

## Purpose
`decCommon.c` is the shared encoding/decoding and conversion layer for all three fixed-size decimal formats: decimal32, decimal64, and decimal128. It is designed to be included into format-specific translation units with compile-time parameterization instead of runtime configuration. The file provides the common representation tables, final-result encoding path, string and packed-BCD conversions, coefficient/exponent extract/set operations, widening/narrowing between adjacent formats, and zero/version helpers.

## Important APIs/Data Structures
- `decFinalize` is the central private routine. It consumes a `bcdnum` descriptor and emits a fully encoded `decFloat`, applying rounding, exponent adjustment, underflow/overflow handling, clamping, and final DPD packing.
- Public construction APIs include `decFloatFromBCD`, `decFloatFromPacked`, `decFloatFromPackedChecked`, `decFloatFromString`, `decFloatFromWider`, `decFloatSetCoefficient`, and `decFloatSetExponent`.
- Public extraction APIs include `decFloatGetCoefficient`, `decFloatGetExponent`, `decFloatToBCD`, `decFloatToPacked`, `decFloatToString`, `decFloatToEngString`, and `decFloatToWider`.
- Format decode/encode tables are key shared data structures: `DECCOMBEXP`, `DECCOMBWEXP`, `DECCOMBMSD`, and `DECCOMBFROM` translate between combination fields, MSDs, and exponent top bits. When `QUAD` is compiled, the file also requests DPD conversion tables from `decDPD.h`.
- `decBiStr` is a small but important helper for case-flexible keyword matching in string parsing, including handling awkward caseless comparisons such as Turkish dotted/dotless-I cases.

## Control Flow
- The file begins by deriving `SINGLE`/`DOUBLE`/`QUAD` and `DEFCONTEXT` from `DECPMAX`, then asserts representation assumptions such as string buffer sizes and character bit patterns.
- `decFinalize` is the dominant control path. For finite numbers it strips leading zeros, computes how many digits must be dropped, applies reround/sticky logic, updates status for `Inexact` and `Underflow`, bumps coefficients under the current rounding mode, then enforces exponent-range rules before encoding sign, combination field, exponent continuation, and DPD coefficient declets into the destination words.
- `decFloatFromString` scans sign, digits, decimal point, and optional exponent in one pass, rejects malformed syntax, handles `Infinity`/`Inf`/`NaN`/`sNaN` textual forms, builds a temporary BCD coefficient buffer, and delegates final normalization to `decFinalize`.
- `decFloatToString` decodes the combination field and DPD declets, reconstructs significand digits through lookup tables, then chooses plain or exponential layout and edits the output buffer in place to insert decimal point and exponent markers.
- Packed/BCD conversion routines are mostly adapters around coefficient extraction/insertion macros plus validation of sign nibble and digit content where the “Checked” API is used.
- Widening and narrowing are asymmetric: `decFloatToWider` re-encodes into the next format without status, while `decFloatFromWider` decodes the wider coefficient/exponent into a `bcdnum` and then narrows through `decFinalize`, which can round and set status.

## Dependencies
- Includes `decCommonSymbols.h` first to support symbol renaming when building inside libgcc.
- Pulls in DPD lookup material from `decDPD.h` under compile-time feature macros.
- Depends on numerous format macros and low-level helpers provided by surrounding decNumber headers and the including translation unit: `DECPMAX`, `DECSTRING`, `DECECONL`, `DFWORD`, `GETCOEFF`, `GETECON`, `GETMSD`, `GETWCOEFF`, `ZEROWORD`, and special/exponent predicates.
- Uses `decContext` only for rounding mode reads and status-bit writes. The file-level contract explicitly says other `decContext` fields are ignored here.
- Consumes `DECSTICKYTAB` from `decContext.c` for reround/sticky-digit behavior.

## Integration Points
- This is the shared substrate that `decBasic.c` builds on; arithmetic code hands intermediate `bcdnum` values to `decFinalize` and uses the combination-field/DPD tables defined here.
- The file is included by format-specific frontends (`decSingle.c`, `decDouble.c`, `decQuad.c`), which determine macro values and concrete exported symbol sets.
- String, packed, and BCD conversion APIs are the primary boundary between external textual/binary representations and the internal DPD-encoded fixed-size decimal format.
- `decCommonSymbols.h` lets libgcc builds remap selected exported table names, so integration with GCC runtime symbol namespaces depends on this file honoring those aliases.

## Risks
- Inclusion-based specialization means compile-time macros fully control layout. A wrong `DECPMAX`, `DECSTRING`, or exponent-width assumption can corrupt every conversion path.
- `decFinalize` and `decFloatQuantize` are noted as having similar rounding code; divergence between the two is an explicit maintenance risk called out in comments.
- String conversion code relies on bit-pattern assumptions for digit characters and manual buffer shifting instead of generic library helpers for performance. That improves speed but raises portability and maintainability risk.
- Table-driven DPD encode/decode logic is efficient but opaque; errors in lookup tables or combination-field mapping produce silent numerical corruption rather than obvious crashes.
- “Checked” and unchecked packed-decimal entry points differ materially in validation guarantees, so callers must choose the right API for untrusted input.

## Test/Build Signals
- Strong compile-time assertions validate supported precisions, output buffer sizing, exponent-string bounds, and character encoding assumptions before code generation proceeds.
- High-value tests are round-trip `FromString`/`ToString`, packed and BCD conversion fidelity, narrowing from wider formats with rounding, underflow/overflow boundaries in `decFinalize`, and canonical zero/NaN/Infinity encodings.
- Instrumented builds with `DECCHECK` expose internal consistency checks in `decFinalize` and optional debug display routines, which are good signals when auditing coefficient length and exponent edge cases.
