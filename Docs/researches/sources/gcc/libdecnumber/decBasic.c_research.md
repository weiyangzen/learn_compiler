# Research: sources/gcc/libdecnumber/decBasic.c

## Purpose
`decBasic.c` supplies the fixed-size decimal arithmetic layer shared by `decDouble` and `decQuad`, explicitly excluding `decSingle`. The file is compiled by inclusion after `decCommon.c`, so it relies on compile-time format selection macros and shared helpers already being in scope. Its scope is broad: core arithmetic (`Add`, `Subtract`, `Multiply`, `Divide`, `FMA`), comparison/classification, logical digitwise operations, quantum/exponent utilities, integral conversions, and NaN/Infinity canonicalization helpers.

## Important APIs/Data Structures
- Public `decFloat *` APIs include arithmetic entry points such as `decFloatAdd`, `decFloatSubtract`, `decFloatMultiply`, `decFloatDivide`, `decFloatDivideInteger`, `decFloatFMA`, `decFloatRemainder`, `decFloatRemainderNear`, `decFloatQuantize`, `decFloatReduce`, `decFloatScaleB`, `decFloatNextPlus`, `decFloatNextMinus`, and `decFloatNextToward`.
- Inspection and conversion APIs include `decFloatClass`, `decFloatClassString`, `decFloatCompare*`, `decFloatDigits`, `decFloatIs*`, `decFloatLogB`, `decFloatToUInt32`, `decFloatToUInt32Exact`, `decFloatToIntegralValue`, and `decFloatToIntegralExact`.
- Private helpers centralize exceptional behavior: `decDivide`, `decCanonical`, `decFiniteMultiply`, `decInfinity`, `decInvalid`, `decNaNs`, `decNumCompare`, `decToIntegral`, and `decToInt32`.
- `bcdnum` is the main transient normalized-number descriptor used before final encoding; it carries sign, exponent, and coefficient span. Large stack buffers hold decoded coefficients in BCD, base-1000, or base-1e9 layouts depending on the algorithm.
- The code is macro-heavy and depends on `decFloat` word accessors (`DFWORD`, `DFBYTE`), special tests (`DFISNAN`, `DFISINF`, `DFISZERO`, `DFISSPECIAL`), coefficient/exponent extractors (`GETCOEFF`, `GETEXPUN`, `GETECON`, `GETMSD`), and DPD conversion tables/macros imported through `decCommon.c`.

## Control Flow
- `decCanonical` is the normalization gate for encoded operands/results. It copies when needed, preserves specials, clears noncanonical NaN/Infinity bits, then scans each DPD declet and rewrites any noncanonical declet through `DPD2BIN`/`BIN2DPD`.
- `decDivide` is the core division engine. It first derives the sign, then handles special operands, zero divisors/dividends, and operation variants (`DIVIDE`, `DIVIDEINT`, `REMAINDER`, `REMNEAR`). For finite nonzero inputs it expands coefficients into base-1e9 arrays, performs quotient estimation/subtraction loops, and finishes by feeding a `bcdnum` into `decFinalize`.
- `decFloatAdd` has a fast path for aligned, same-sign finite operands whose MSD sum cannot overflow. Otherwise it falls back to slower decoded-coefficient alignment and addition/subtraction handling, with special-value exits early.
- Public wrappers such as `decFloatDivide` and `decFloatDivideInteger` are thin selectors over `decDivide`, while remainder variants reuse the same engine with different operation flags.
- `decNaNs`, `decInvalid`, and `decInfinity` consolidate exceptional-result formation so the arithmetic entry points can branch out early on specials instead of duplicating payload/sign handling.
- `decNumCompare` performs a sign-first compare, then special handling, then exponent-difference short-circuiting, and only decodes full coefficients when overlap requires a digitwise compare. Total-order mode uses exponent as a tie-breaker when numeric values compare equal.
- `decToInt32` and `decToIntegral` reuse `decFloatQuantize` to round toward integral forms, temporarily swapping the context rounding mode and carefully restoring saved status depending on whether exactness should be surfaced.

## Dependencies
- Must be included after `decCommon.c`; the file errors out if `QUAD` is not defined or if `SINGLE` is active.
- Consumes tables and helpers defined earlier in the inclusion chain, especially DPD lookup tables, combination-field decode tables, `decFinalize`, and `decFloatZero`.
- Uses `decContext` only for status accumulation and reading `round`; most routines OR status flags directly instead of calling context helpers.
- Relies on constants and macros from the broader decNumber headers: `DECPMAX`, `DECWORDS`, `DECLETS`, `DECEMAX`, `DECQTINY`, `BILLION`, rounding enums, and exception bits.

## Integration Points
- This file is the arithmetic implementation body for format-specific compilation units such as `decDouble.c` and `decQuad.c`.
- It hands normalized intermediate results to `decFinalize` from `decCommon.c`, which performs rounding, clamping, overflow/underflow decisions, and final encoding.
- It shares status conventions and reround semantics with `decContext.c` via global tables like `DECSTICKYTAB` and exception constants.
- Its public APIs form the operator layer consumed by other libdecnumber code and, through GCC integration, by runtime decimal floating-point support.

## Risks
- Inclusion-based compilation means ordering is non-negotiable; changing `decCommon.c` macros or helper signatures can silently break this file across multiple formats.
- The code contains many manually managed stack buffers sized from format macros. Any mismatch in assumed digit counts, declet counts, or padding rules risks subtle memory corruption.
- Special-value and canonicalization logic is duplicated across many entry points through helper calls; a bug in helper selection order can alter IEEE 754 edge cases broadly.
- Several paths mutate `set->round` or OR into `set->status` directly. Reentrancy and caller assumptions about untouched status fields are fragile if wrappers are changed.
- Fast paths in `decFloatAdd` and encoded-range checks in `decToInt32` depend on bit-level invariants; they are efficient but difficult to audit and easy to regress with format-layout changes.

## Test/Build Signals
- Compile-time guards verify the file is only built in double/quad configurations and only after `decCommon.c`.
- Behavior-sensitive areas worth exercising are: aligned fast-path addition, noncanonical declet canonicalization, division by zero vs. `0/0`, signed infinities, sNaN quieting, quantize-based integral conversions, total-order compares, and `Int32` range edges.
- The file includes optional debug assertions and tracing hooks behind `DECCHECK`/`DECTRACE`, which are useful signals for coefficient-length, sign, and exponent invariants during instrumented builds.
