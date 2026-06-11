## `sources/binutils-gdb/libdecnumber/decBasic.c`
- Purpose: shared arithmetic core for fixed-size decimal floating types `decDouble` and `decQuad`; it is included after `decCommon.c` and provides most public arithmetic/value APIs plus local helpers.
- Important symbols/configuration:
  - Compile-time gates: `SINGLE/DOUBLE/QUAD`, `DECUSE64`, `DECLITEND`, `DECPMAX`, `DECLETS`, `DECWORDS`.
  - Local helpers: `decCanonical`, `decDivide`, `decFiniteMultiply`, `decInfinity`, `decInvalid`, `decNaNs`, `decNumCompare`, `decToIntegral`, `decToInt32`.
  - Public entry points visible here include `decFloatAdd`, `decFloatMultiply`, `decFloatFMA`, `decFloatDivide*`, `decFloatCompare*`, logical digit ops, quantization/reduction, nextafter-style helpers, and integer conversion wrappers.
- Dependencies: relies heavily on macros/tables defined earlier in the include chain (`DFWORD`, `GETCOEFF*`, `DECCOMB*`, `BIN2DPD`, `DPD2BIN`, `DECSTICKYTAB`, `DECPOWERS`) and on `decFinalize` from `decCommon.c`; status/rounding semantics come from `decContext`.
- Integration role: this is the numeric execution engine sitting between raw IEEE 754 decimal encoding and final packing. Most operations decode coefficients to BCD or base-`10^9`, perform arithmetic, then normalize/round through `decFinalize`.
- Risks:
  - Extremely macro- and layout-dependent; correctness hinges on compile-time constants and exact buffer sizing.
  - Separate 32-bit and 64-bit arithmetic paths in division/multiplication increase maintenance risk.
  - Endian-specific BCD add/subtract paths and pointer-heavy complement logic are easy to break.
  - Many routines mutate `set->status` directly and temporarily override `set->round`; callers must tolerate that contract.
- Study notes:
  - `decFloatAdd` has a notable fast path for same-sign, same-exponent, no-overflow addition, and a slower BCD path for alignment/complement arithmetic.
  - `decDivide` is long-division in base `10^9`, with quotient later converted back to BCD for rounding/remainder handling.
  - `decFiniteMultiply` uses lazy carry resolution, then converts the base-`10^9` accumulator to BCD before finalize.

## `sources/binutils-gdb/libdecnumber/decCommon.c`
- Purpose: shared support layer for all fixed-size decimal formats (`decSingle`, `decDouble`, `decQuad`): encoding/decoding fields, final rounding/storage, string conversion, wider/narrower conversion, and coefficient/exponent getters/setters.
- Important symbols/configuration:
  - Format selection is compile-time via `DECPMAX`, defining `SINGLE/DOUBLE/QUAD` and default context kind.
  - Core tables: `DECCOMBEXP`, `DECCOMBWEXP`, `DECCOMBMSD`, `DECCOMBFROM`; for `QUAD`, it also pulls `decDPD.h` lookup tables.
  - Central helper: `decFinalize`, which rounds, detects underflow/overflow/clamping, and encodes back into packed decimal float layout.
  - Conversion APIs: `decFloatFromBCD/Packed/String/Wider`, `decFloatToBCD/Packed/String/EngString/Wider`, plus coefficient/exponent accessors.
- Dependencies: `decCommonSymbols.h`, many format macros from the includer, `DECSTICKYTAB`/`DECPOWERS` from `decContext.c`, and `decDPD.h` for DPD/BCD conversion tables.
- Integration role: this is the format/serialization backbone. `decBasic.c` computes in decoded form and returns through `decFinalize`; user-facing string and packed-decimal interfaces also land here.
- Risks:
  - Included-source design means symbol visibility and macro state must be exactly right.
  - `decFinalize` duplicates rounding logic also seen in `decFloatQuantize`; behavior changes likely need mirrored edits.
  - Manual string parsing/formatting uses tight size assumptions (`DECSTRING`, `DECEMAXD`) and pointer arithmetic.
  - Canonicalization and subnormal/overflow folding depend on subtle exponent/length invariants.
- Study notes:
  - Read `decFinalize` first; it explains the library’s rounding, sticky-bit, overflow, and encoding policy.
  - `decFloatFromString` supports arbitrary-length finite input by truncating to `DECPMAX+1` digits plus sticky information before finalization.
  - `decFloatToString` and `decFloatToEngString` both decode DPD declets directly rather than round-tripping through higher-level decimal structures.

## `sources/binutils-gdb/libdecnumber/decCommonSymbols.h`
- Purpose: tiny symbol-renaming shim to avoid exported-name collisions in some libgcc builds.
- Important symbols/configuration:
  - Include guard `DECCOMMONSYMBOLS`.
  - Under `IN_LIBGCC2`, remaps `DECCOMBFROM` and `DECCOMBMSD` to `__decCOMBFROM` and `__decCOMBMSD`.
- Dependencies: consumed by `decCommon.c`; behavior depends entirely on whether `IN_LIBGCC2` is defined at compile time.
- Integration role: isolates table symbol names for embedded/runtime-library use without changing the rest of the implementation.
- Risks: very small file, but incorrect macro state here would produce link-time or ODR-style symbol conflicts rather than obvious compile failures.
- Study notes: this file matters only because `decCommon.c` exposes shared lookup tables when building the `QUAD` variant.

## `sources/binutils-gdb/libdecnumber/decContext.c`
- Purpose: implementation of the decimal arithmetic context object: defaults, rounding mode access, status/trap handling, endian self-test, and status-string conversion.
- Important symbols/configuration:
  - Exported constants: `DECSTICKYTAB` (reround/sticky mapping) and `DECPOWERS`.
  - Context lifecycle and status APIs: `decContextDefault`, `decContextSetStatus`, `decContextSetStatusQuiet`, clear/save/restore/test helpers, rounding getters/setters.
  - String/status mapping: `decContextSetStatusFromString*`, `decContextStatusToString`.
  - Endian probe: `decContextTestEndian`, backed by local `LITEND`.
- Dependencies: standard `string.h`, optional `stdio.h`, plus local project headers `dconfig.h`, `decContext.h`, `decNumberLocal.h`; uses `raise(SIGFPE)` for traps.
- Integration role: supplies the shared execution context consumed throughout `decCommon.c` and `decBasic.c`; arithmetic code reads `round` and ORs/raises status bits through this API contract.
- Risks:
  - Trap behavior is process-visible: `decContextSetStatus` may raise `SIGFPE`.
  - The implementation assumes only `status` and `round` are touched by fixed-size arithmetic, which is easy to violate if callers expect full-context semantics.
  - String-to-status mapping is exact-string based and returns `NULL` for unknown/multiple conditions.
- Study notes:
  - `DECSTICKYTAB` is a key cross-file dependency used by rounding paths in `decCommon.c` and `decBasic.c`.
  - `decContextDefault` shows the intended IEEE defaults for decimal32/64/128 and is the clearest place to confirm precision/exponent/clamp policy.
