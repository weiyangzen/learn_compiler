# Research: sources/gcc/libdecnumber/decNumber.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7c1b3e161e9d_0001: lines 1-6369
- chunk_a41c01883b58_0002: lines 6370-8137

## Synthesized Findings

### chunk_7c1b3e161e9d_0001 lines 1-6369

# Chunk Research: chunk_7c1b3e161e9d_0001

Source path: `sources/gcc/libdecnumber/decNumber.c`
Line range: 1-6369

## Scope

This chunk covers the front 6,369 lines of `decNumber.c`, the main arbitrary-precision decimal arithmetic implementation for GCC's copy of the decNumber library. The range includes module documentation, constants, local prototypes, all public conversion/operator/utility entry points implemented before the helper tail, and the beginning of the low-level `decUnitAddSub` helper. The file continues past this chunk, so several helper definitions used here are declared but resolved later.

## Module Role

`decNumber.c` implements General Decimal Arithmetic over the `decNumber` structure defined in `decNumber.h`. Numbers are stored as:

- `digits`: significant digit count.
- `exponent`: unbiased base-10 exponent.
- `bits`: sign and special-value flags (`DECNEG`, `DECINF`, `DECNAN`, `DECSNAN`).
- `lsu[]`: least-significant-first coefficient units, each holding `DECDPUN` decimal digits.

The implementation is precision- and context-driven. Most public operators take a `decContext *set`, use `set->digits`, `set->emax`, `set->emin`, `set->round`, `set->clamp`, and optionally `set->extended`, then accumulate local status bits before applying them to the context near return. This delayed status application is important because `decContextSetStatus` may trap and not return.

## Public APIs in This Chunk

### Conversions

- `decNumberFromInt32(decNumber *dn, Int in)`: converts signed 32-bit integer to a finite integer `decNumber`. Special-cases `BADINT` / most-negative value before calling the unsigned path, then restores sign.
- `decNumberFromUInt32(decNumber *dn, uInt uin)`: writes coefficient units by repeated division by `DECDPUNMAX+1`, then counts digits with `decGetDigits`.
- `decNumberToInt32(const decNumber *dn, decContext *set)`: accepts only finite exponent-zero values with at most 10 digits and signed 32-bit range. Sets `DEC_Invalid_operation` on special values, fraction/exponent mismatch, or out-of-range values.
- `decNumberToUInt32(const decNumber *dn, decContext *set)`: similar to signed conversion, but rejects negative nonzero values and enforces unsigned 32-bit range.
- `decNumberToString(const decNumber *dn, char *string)`: public scientific string wrapper around `decToString(..., eng=0)`.
- `decNumberToEngString(const decNumber *dn, char *string)`: public engineering string wrapper around `decToString(..., eng=1)`.
- `decNumberFromString(decNumber *dn, const char chars[], decContext *set)`: parses signs, decimal point, exponent suffix, infinities, NaNs, sNaNs, and NaN payloads. Builds coefficient units directly when precision fits; otherwise uses stack or heap temporary units, then calls `decSetCoeff` and `decFinalize`.
- `decNumberGetBCD(const decNumber *dn, uByte *bcd)`: exports coefficient digits as most-significant-first BCD bytes.
- `decNumberSetBCD(decNumber *dn, const uByte *bcd, uInt n)`: imports coefficient digits from most-significant-first BCD bytes. It assumes target storage is large enough.

### Arithmetic and Logical Operators

- `decNumberAbs`: implements absolute value by adding/subtracting against zero with `decAddOp`.
- `decNumberAdd`: wrapper over `decAddOp(..., negate=0)`.
- `decNumberSubtract`: wrapper over `decAddOp(..., negate=DECNEG)`.
- `decNumberMinus`: unary minus by `0 - rhs` through `decAddOp`.
- `decNumberPlus`: unary plus by `0 + rhs` through `decAddOp`, used as a rounding/finalization operation.
- `decNumberMultiply`: wrapper over `decMultiplyOp`.
- `decNumberDivide`: wrapper over `decDivideOp(..., DIVIDE)`.
- `decNumberDivideInteger`: wrapper over `decDivideOp(..., DIVIDEINT)`.
- `decNumberRemainder`: wrapper over `decDivideOp(..., REMAINDER)`.
- `decNumberRemainderNear`: wrapper over `decDivideOp(..., REMNEAR)`.
- `decNumberFMA`: fused multiply-add. Multiplies with widened precision/exponent bounds using `decMultiplyOp`, then adds the third operand with one final rounding through `decAddOp`.
- `decNumberPower`: handles integer powers directly with exponentiation by squaring and non-integer powers as `exp(ln(lhs) * rhs)`. It performs extensive special-case handling for zeros, infinities, negative bases, `0**0`, integer-vs-non-integer exponents, and subset arithmetic.
- `decNumberExp`: public wrapper for `decExpOp` with math-range checks and optional subset operand rounding.
- `decNumberLn`: public wrapper for `decLnOp` with math-range checks and subset-specific zero handling.
- `decNumberLog10`: computes exact powers of ten directly when possible, otherwise computes `ln(rhs) / ln(10)` using internal `decLnOp` and `decDivideOp`.
- `decNumberLogB`: returns adjusted exponent by IEEE 754 rules; zero produces negative infinity and division-by-zero status.
- `decNumberSquareRoot`: variable-precision square root using Hull and Abrham's Newton method plus correction checks for proper rounding.
- `decNumberQuantize`: wrapper over `decQuantizeOp(..., quant=1)`, matching RHS exponent.
- `decNumberRescale`: wrapper over `decQuantizeOp(..., quant=0)`, interpreting RHS value as requested exponent.
- `decNumberNormalize`: alias wrapper to `decNumberReduce`.
- `decNumberReduce`: rounds/copies, finalizes, then strips trailing zeros with internal `decTrim`.
- `decNumberToIntegralExact`: rounds finite negative-exponent values to exponent zero via `decNumberQuantize`; preserves sNaN signaling and reports inexact when appropriate.
- `decNumberToIntegralValue`: calls exact variant under trap-disabled temporary context and propagates only invalid-operation status to caller.

### Logical Digit Operators

These require finite, non-negative, exponent-zero operands with all digits either 0 or 1:

- `decNumberAnd`: digitwise AND.
- `decNumberOr`: digitwise OR.
- `decNumberXor`: digitwise XOR.
- `decNumberInvert`: digitwise NOT across `set->digits` digits.

Each loops unit-by-unit and digit-by-digit, checks for invalid decimal digits greater than 1, and returns an exponent-zero positive finite result.

### Comparison and Selection APIs

- `decNumberCompare`: signum compare through `decCompareOp(..., COMPARE)`.
- `decNumberCompareSignal`: compare that treats quiet NaNs as signaling via `COMPSIG`.
- `decNumberCompareTotal`: total ordering via `COMPTOTAL`.
- `decNumberCompareTotalMag`: copies negative operands into temporary storage with sign cleared, then uses total compare.
- `decNumberMax`, `decNumberMaxMag`, `decNumberMin`, `decNumberMinMag`: use `decCompareOp` to select operands by IEEE max/min rules, including NaN handling and equality tie-breaking.
- `decNumberSameQuantum`: returns `1` when exponents match, or both operands are NaNs, or both operands are infinities; otherwise returns `0`.

### Next, Shift, Rotate, Scale

- `decNumberNextMinus`: computes next representable value toward negative infinity using a tiny decrement and floor rounding; special-cases `+Infinity` to maximum finite value.
- `decNumberNextPlus`: computes next representable value toward positive infinity using a tiny increment and ceiling rounding; special-cases `-Infinity` to maximum finite negative value.
- `decNumberNextToward`: compares `lhs` and `rhs`; returns signed copy when equal, otherwise delegates the tiny add/subtract strategy in the direction of `rhs`.
- `decNumberScaleB`: adjusts `lhs->exponent` by an integer RHS after validating RHS range, then finalizes.
- `decNumberShift`: decimal coefficient shift without exponent adjustment; validates RHS integer in `[-set->digits, set->digits]`.
- `decNumberRotate`: decimal coefficient rotation across exactly `set->digits` digits. It pads to full precision, shifts partially, then rotates units using triple reverse.

### Utilities

- `decNumberClass`: maps a value to `enum decClass` using special, normal, subnormal, zero, and sign tests.
- `decNumberClassToString`: maps class enum to string constants from `decContext.h`.
- `decNumberCopy`: explicit field and coefficient copy. Avoids whole-struct assignment to prevent copying padding or unused spill area.
- `decNumberCopyAbs`: quiet copy with sign cleared.
- `decNumberCopyNegate`: quiet copy with sign toggled.
- `decNumberCopySign`: quiet copy of `lhs` with sign from `rhs`.
- `decNumberIsNormal`: finite nonzero adjusted exponent >= `set->emin`.
- `decNumberIsSubnormal`: finite nonzero adjusted exponent < `set->emin`.
- `decNumberTrim`: public unconditional trailing-zero removal using an internal base context.
- `decNumberVersion`: returns `DECVERSION`.
- `decNumberZero`: writes canonical finite positive zero with one coefficient digit.

## Internal APIs Defined or Partially Defined in This Chunk

- `decToString`: formats finite, infinity, NaN, and sNaN values in scientific or engineering notation. It emits coefficient digits from msu to lsu and constructs exponent text manually.
- `decAddOp`: shared add/subtract implementation, including zero fast paths, aligned one-unit fast paths, exponent padding, status accumulation, finalization, and exact-zero sign rules.
- `decDivideOp`: shared divide, integer divide, remainder, and remainder-near implementation using non-restoring long division with unit-based quotient estimates.
- `decMultiplyOp`: shared multiply implementation. Uses classic unit multiplication or, when enabled by `DECUSE64 && DECDPUN < 5`, a chunked 64-bit fast path with lazy carry.
- `decExpOp`: internal exponential using Hull/Abrham-style variable-precision series, tiny-result fast path, postconditioning by repeated squaring, and final rounding.
- `LNnn[90]`: logarithm initial-estimate table for `decLnOp`, indexed by first two significant digits of the normalized fraction.
- `decLnOp`: internal natural logarithm using initial estimate from `LNnn`, fast paths for ln(2) and ln(10), then Newton iteration with `exp(-a) * x - 1`.
- `decQuantizeOp`: shared quantize/rescale helper, including special-value logic, requested-exponent validation, coefficient shrinking/expansion, quantize-specific invalid-operation behavior, and underflow suppression.
- `decCompareOp`: shared compare/min/max/total-order helper with NaN, sNaN, total-order, max/min, magnitude, and tie-breaking logic.
- `decCompare`: numeric compare helper for non-NaN operands, optionally absolute-value comparison.
- `decUnitCompare`: compares non-negative coefficient unit arrays, including exponent padding by subtracting via `decUnitAddSub` when unaligned.
- `decUnitAddSub`: begins in this chunk but is not complete here. Visible setup computes result bounds, handles initial B shift/padding and in-place copy cases, then begins the two-loop add/subtract strategy.

## Constants, Flags, and Lookup State

- `d2utable[DECMAXD2U+1]`: public lookup table used by `D2U(d)` for digit-count-to-unit-count conversion.
- `uarrone[1]`: one-unit constant `{1}`, used by later incrementing logic and declared in this chunk.
- Operator flag constants:
  - Division family: `DIVIDE`, `REMAINDER`, `DIVIDEINT`, `REMNEAR`.
  - Compare family: `COMPARE`, `COMPMAX`, `COMPMIN`, `COMPTOTAL`, `COMPNAN`, `COMPSIG`, `COMPMAXMAG`, `COMPMINMAG`.
- Local status/sentinel constants:
  - `DEC_sNaN`: internal status marker indicating sNaN signaling occurred.
  - `BADINT`: integer-conversion failure sentinel.
  - `BIGEVEN`, `BIGODD`: large integer parity sentinels from `decGetInt`.
- Granularity-dependent aliases:
  - `eInt` / `ueInt` are `Int` / `uInt` for `DECDPUN <= 4`, otherwise `Long` / `uLong`.
  - `QUOT10` uses reciprocal multiplication for divide-by-powers-of-ten when `DECDPUN <= 4`.
- `FASTMUL` inside `decMultiplyOp`: enables 64-bit chunked multiplication when `DECUSE64 && DECDPUN < 5`.
- `LNnn[90]`: table for logarithm initial estimates.

## Control Flow Patterns

### Public Wrapper Pattern

Most public arithmetic functions follow this shape:

1. Initialize `uInt status=0`.
2. Optionally validate operands under `DECCHECK`.
3. Call an internal operation helper (`decAddOp`, `decDivideOp`, `decMultiplyOp`, `decCompareOp`, etc.).
4. Apply `decStatus(res, status, set)` only at the end if status is nonzero.
5. Under `DECCHECK`, call `decCheckInexact` for operators expected to produce full-precision inexact results.

This separation lets internal helpers be used by allocation-owning routines without risking a non-returning trap before cleanup.

### Allocation-Protection Pattern

Routines that can allocate use:

- Local stack buffers sized with `D2N(...)` or `SD2U(...)`.
- Heap buffers only when `needbytes > sizeof(local_buffer)`.
- A `do { ... } while(0)` block so errors can `break` to a common cleanup area.
- `free(...)` after the block and before `decStatus`.

Examples include `decNumberFromString`, `decNumberCompareTotalMag`, `decNumberFMA`, `decNumberPower`, `decNumberLog10`, `decNumberSquareRoot`, `decAddOp`, `decDivideOp`, `decMultiplyOp`, `decExpOp`, `decLnOp`, `decQuantizeOp` under subset, `decCompareOp` under subset, and `decUnitCompare`.

### Special-Value Handling

Most helpers first inspect `DECSPECIAL` through `SPECIALARG` or `SPECIALARGS`:

- NaNs are routed to `decNaNs`, which is declared here and defined after this chunk.
- Signaling NaNs add `DEC_sNaN` and usually become quiet NaNs.
- Infinities get operation-specific rules:
  - Add/subtract: opposite-sign infinities are invalid.
  - Multiply: infinity times finite zero is invalid.
  - Divide: infinity/infinity and 0/0 are invalid; finite nonzero divided by zero becomes signed infinity.
  - Remainder of infinity or division by zero is invalid.
  - Logarithms and square root define their IEEE-style edge cases explicitly.

### Finalization and Rounding

Coefficient-producing helpers generally:

1. Produce an exact or over-precision unit array.
2. Set `res->bits` and `res->exponent`.
3. Call `decSetCoeff` or `decCopyFit` to fit precision and produce a residue.
4. Call `decFinish` or `decFinalize` to apply rounding, overflow, subnormal, underflow, clamp, and subset cleanup rules.

`decFinish`, `decFinalize`, `decSetCoeff`, `decApplyRound`, `decSetOverflow`, and `decSetSubnormal` are central to correctness but are defined after this chunk.

## State and Data Mutation

- Operands are normally read-only. Public comments say operands may overlap with `res`, but non-result operands must not overlap each other.
- In-place result use is supported by copying or using temporary buffers when destructive overlap is possible. `decAddOp`, `decDivideOp`, `decMultiplyOp`, `decCompareTotalMag`, and `decNumberPower` have explicit buffer selection for alias safety.
- `decContext.status` is not usually mutated directly in helpers. Status bits accumulate in a local `uInt` and are committed through `decStatus` / `decContextSetStatus` at the end of public routines.
- `decNumberToIntegralValue` intentionally uses a trap-disabled temporary context and manually ORs only `DEC_Invalid_operation` into the caller context.
- Under `DECALLOC`, `malloc` and `free` are macro-remapped to `decMalloc` and `decFree`; `decAllocBytes` is declared in this chunk when enabled, but allocator implementations are after this chunk.
- `decNumberFromString`, mathematical functions, and large arithmetic functions allocate temporary unit or `decNumber` buffers only when local buffers are insufficient.

## Dependencies

### Headers

- `<stdlib.h>`: `malloc`, `free`, `abs`.
- `<stdio.h>`: debug printing under trace/check paths.
- `<string.h>`: `strcpy` and string/memory helpers.
- `<ctype.h>`: included for character case handling, though this chunk mostly uses manual checks and `decBiStr`.
- `dconfig.h`: GCC/host configuration, including endian-related definitions pulled by local headers.
- `decNumber.h`: public `decNumber` structure, flags, function prototypes, and public macros.
- `decNumberLocal.h`: local integer aliases, `D2U`, `D2N`, `SD2U`, `MSUDIGITS`, `TODIGIT`, `X10`, `MAXI`, `MINI`, `DECPOWERS`, `DECDPUNMAX`, limits, and shared tables.
- `decContext.h` indirectly via `decNumber.h`: `decContext`, rounding modes, status flags, `DEC_MAX_MATH`, class strings, context APIs.

### Internal Helpers Declared Before Use

This chunk depends heavily on local helpers, some defined in this chunk and some after:

- Defined in this chunk: `decToString`, `decAddOp`, `decDivideOp`, `decMultiplyOp`, `decExpOp`, `decLnOp`, `decQuantizeOp`, `decCompareOp`, `decCompare`, `decUnitCompare`, partial `decUnitAddSub`.
- Declared here but defined after line 6369: `decBiStr`, `decCheckMath`, `decApplyRound`, `decCopyFit`, `decDecap`, `decFinalize`, `decFinish` when `DECSUBSET`, `decGetDigits`, `decGetInt`, `decNaNs`, `decReverse`, `decRoundOperand` when `DECSUBSET`, `decSetCoeff`, `decSetMaxValue`, `decSetOverflow`, `decSetSubnormal`, `decShiftToLeast`, `decShiftToMost`, `decStatus`, `decTrim`, and the rest of `decUnitAddSub`.

### External Tables and Functions

- `DECPOWERS` via local alias `powers`, from shared decNumber data.
- `DECSTICKYTAB` and DPD tables are declared by `decNumberLocal.h`; not all are used in this chunk.
- `decContextDefault` and `decContextSetStatus` are used for temporary contexts and status reporting.

## Important Algorithms

### String Parsing

`decNumberFromString` performs syntax scanning before numeric construction:

- Accepts optional sign, digits, optional dot, and optional exponent.
- Allows case-insensitive `Inf`, `Infinity`, `NaN`, and `sNaN` via `decBiStr` or manual character tests.
- Strips leading zeros while preserving one zero for all-zero coefficients.
- Adjusts exponent by decimal point position.
- Assembles coefficient from msd to lsd into units, with separate paths for `DECDPUN == 1` and `DECDPUN > 1`.
- Uses `decSetCoeff` plus `decFinalize` for over-precision input or exponent-range checks.

### Addition and Subtraction

`decAddOp`:

- Handles subset lost-digit rounding when enabled.
- Handles NaNs and infinities before finite math.
- Optimizes zero operands, preserving IEEE zero-sign and exponent rules.
- Uses a one-unit fast path for aligned small operands.
- Aligns exponents by padding one operand virtually or by shifting/multiplying coefficient units.
- Uses `decUnitAddSub` for coefficient arithmetic.
- Uses temporary accumulator storage when rounding, carry/borrow, or aliasing risks require it.
- Applies `decSetCoeff`, `decFinish`, and exact-zero sign fixups.

### Division and Remainder

`decDivideOp`:

- Implements divide, divide-integer, remainder, and remainder-near in one routine.
- Handles all special values and zero cases before long division.
- Computes a working adjusted exponent from operand exponents and digit counts.
- Uses non-restoring long division with two-unit or one-unit estimates to avoid overestimating the divisor multiple.
- Builds quotient units in an accumulator and keeps residual dividend in `var1`.
- For exact divide, strips spurious trailing zeros when exponent permits.
- For remainder-near, compares `2*remainder` with divisor and adjusts by subtracting divisor when needed, including quotient-odd tie behavior.
- Converts final coefficient through `decSetCoeff` and `decFinish`.

### Multiplication

`decMultiplyOp`:

- Handles NaNs and infinities up front.
- Swaps operands to make the shorter operand the multiplier.
- Under `FASTMUL`, chunks operands into base `10**8` or `10**9`, uses a `uLong` accumulator, and resolves carries lazily.
- Otherwise performs classic long multiplication by repeated `decUnitAddSub`.
- Detects exponent addition wrap for large negative exponents and forces a safe underflow path.
- Fits the exact product through `decSetCoeff` and `decFinish`.

### Exponential

`decExpOp`:

- Handles infinities, NaNs, and exact zero.
- Fast-paths tiny inputs to a rounded `1.000...` result with inexact/rounded status.
- Normalizes input so `x` is small enough for series calculation, with leverage controlled by adjusted exponent `h`.
- Evaluates the power series using a double-precision accumulator to reduce round-off accumulation.
- Applies postconditioning by raising the series result to `10**h` through repeated squaring.
- Copies and rounds through `decCopyFit` and `decFinish`.

### Natural Logarithm

`decLnOp`:

- Handles NaNs, infinities, zero, and negative operands.
- Fast-paths ln(10) and ln(2) up to 40 digits using string constants and `decNumberFromString`.
- Builds an initial estimate from `r * ln(10) + ln(f)`, with `ln(f)` from the `LNnn` table.
- Iterates Newton correction `a = a + x * exp(-a) - 1`, using `decExpOp`, `decMultiplyOp`, and `decAddOp`.
- Increases precision by doubling until the adjustment cannot affect final rounding.
- Finalizes with `decCopyFit` and `decFinish`.

### Square Root

`decNumberSquareRoot`:

- Uses Hull/Abrham variable-precision Newton iteration.
- Reduces input to fraction/exponent form and computes an initial approximation from constants.
- Iteratively applies `0.5 * (a + f/a)` up to `maxp`.
- Performs correction by comparing squares of `a +/- 0.5 ulp` against the normalized operand under directed rounding.
- Checks exactness by squaring trimmed result and comparing with original input.
- Handles preferred exponent, clamping, subnormal/underflow status, and exact trailing-zero dropping.

## Risks and Edge Cases

- Trap ordering is critical. Calling `decStatus` before freeing heap buffers could leak memory or bypass cleanup if a trap long-jumps.
- Several exponent calculations can overflow 31-bit `Int` if order is changed. The file explicitly notes this around multiplication and division.
- `decUnitAddSub` is performance-critical and partially outside this chunk. Many higher-level operations rely on its sign, carry, length, aliasing, and shifted-multiplier behavior.
- `decNumberSetBCD` starts writing at `dn->lsu + D2U(dn->digits) - 1`, then sets `dn->digits = n`. This assumes the preexisting `dn->digits` describes enough allocated storage; callers must obey the documented storage contract.
- Logical digit operations validate each decimal digit lazily during digit loops. Invalid digits may only be detected after partial result writes.
- `decNumberPower` has many special cases where exactness, sign, subset mode, and infinity/zero rules interact. Changes to `decGetInt`, `decCheckMath`, or finalization helpers can alter behavior.
- `decNumberLog10` and `decLnOp` use string constants for ln(10)/ln(2); correctness depends on `decNumberFromString` rounding these constants under a half-even temporary context.
- Many local buffers are intentionally oversized to serve nested math calls. Reducing them may increase allocation frequency or expose memory-failure paths.
- Under `DECSUBSET`, many routines allocate rounded operand copies through `decRoundOperand`. That helper is outside this chunk, so subset semantics cannot be fully verified here.
- `DEC_sNaN` is an internal status bit outside public status groups. Public status application must strip or handle it correctly in `decStatus`, defined after this chunk.

## Unresolved Cross-Chunk References

The following referenced behavior is visible but not fully resolved within lines 1-6369:

- `decUnitAddSub` begins at line 6331 and continues past line 6369. Its complete loops, carry handling, division avoidance, sign return, and final length calculation are not visible in this chunk.
- `decSetCoeff`, `decApplyRound`, `decFinalize`, `decFinish`, `decSetOverflow`, and `decSetSubnormal` control most rounding, overflow, underflow, subnormal, clamping, and residue behavior. They are declared here but implemented after this chunk.
- `decCopyFit` is used widely for precision fitting but is defined later.
- `decTrim` is used by `decNumberReduce`, `decNumberTrim`, `decNumberSquareRoot`, and subset post-processing, but its implementation is after this chunk.
- `decShiftToLeast`, `decShiftToMost`, and `decReverse` are core coefficient movement helpers used by shift, rotate, add, divide, quantize, and square-root paths, but their bodies are later.
- `decGetDigits` and `decGetInt` are fundamental coefficient inspection helpers declared here but implemented after the requested range.
- `decNaNs` and `decStatus` determine NaN propagation, sNaN conversion, invalid-operation results, and final status application. Their implementations are after this chunk.
- `decCheckMath` and `decRoundOperand` are required for math restrictions and subset lost-digit behavior, but are after this chunk.
- Optional debug/check/allocation helpers under `DECCHECK`, `DECTRACE`, and `DECALLOC` are declared in this chunk and implemented later.

## Research Notes

- The chunk is internally coherent as the API-facing half of `decNumber.c`, but it is not self-contained. The correctness of nearly every arithmetic result depends on finalization and coefficient helper definitions after line 6369.
- The most important visible design invariant is delayed status setting. Internal helpers may accumulate status, but public functions generally report it only after cleanup.
- The second key invariant is least-significant-unit coefficient storage. Most algorithms operate from `lsu` upward, with explicit msu calculations using `D2U(digits)-1`.
- The requested line range ends at a high-risk boundary: a partial low-level arithmetic helper. Any merged per-file report should reconcile this chunk with the continuation before drawing conclusions about raw unit arithmetic.


### chunk_a41c01883b58_0002 lines 6370-8137

# Chunk Research: chunk_a41c01883b58_0002

Source path: `sources/gcc/libdecnumber/decNumber.c`
Line range: 6370-8137

## Scope

This chunk covers the final part of `decUnitAddSub` and a dense set of internal helpers used by the decNumber arithmetic implementation. The visible helpers manage base-`DECDPUN` unit arithmetic, trailing-zero trimming, digit shifting, coefficient fitting and rounding, final exponent/range processing, overflow/subnormal construction, integer extraction, NaN propagation, status application, digit counting, debug/check utilities, and optional accountable allocation wrappers.

Most APIs in this range are `static` implementation details. The main externally visible symbol in the chunk is `decNumberShow`, and only when `DECTRACE | DECCHECK` is enabled.

## APIs And Helpers

- `decUnitAddSub(...)`, starting before this chunk and ending at line 6568, finishes multi-unit add/subtract with signed carry/borrow propagation and returns the result unit count, negated when the result borrowed.
- `decTrim(dn, set, all, noclamp, dropped)` removes trailing zero digits, updates exponent and digit count, honors context clamping unless `noclamp` is set, and reports dropped digits.
- `decReverse(ulo, uhi)` reverses a `Unit` array in place without changing digits inside each unit.
- `decShiftToMost(uar, digits, shift)` appends zero digits at the least-significant end by moving existing digits toward more-significant positions and returns the new digit count.
- `decShiftToLeast(uar, units, shift)` discards least-significant digits by shifting remaining digits down and returns the new unit count.
- `decRoundOperand(dn, set, status)`, under `DECSUBSET`, allocates and returns a rounded copy of an operand and raises lost-digits status when the rounded copy is inexact.
- `decCopyFit(dest, src, set, residue, status)` copies sign/exponent and delegates coefficient truncation/copying to `decSetCoeff`.
- `decSetCoeff(dn, set, lsu, len, residue, status)` copies or truncates a coefficient to context precision, updates exponent, digit count, residue, `DEC_Rounded`, and `DEC_Inexact`.
- `decApplyRound(dn, set, residue, status)` applies pending guard/sticky residue according to the context rounding mode and can call overflow/subnormal handling for all-nines or all-zero boundary cases.
- `decFinish(dn, set, residue, status)`, under `DECSUBSET`, performs subset-mode finishing before calling `decFinalize`.
- `decFinalize(dn, set, residue, status)` checks subnormal boundaries, applies final rounding, detects overflow, and applies IEEE exponent clamping.
- `decSetOverflow(dn, set, status)` sets the result to infinity or maximum finite value according to sign and rounding mode, and raises overflow/inexact/rounded status.
- `decSetMaxValue(dn, set)` constructs positive `Nmax` for the context precision and `emax`.
- `decSetSubnormal(dn, set, residue, status)` processes values below `Emin`, including subset hard-underflow behavior, Etiny rescaling, rounding, clamping, and underflow status.
- `decCheckMath(rhs, set, status)` validates math-function limits against `DEC_MAX_MATH`.
- `decGetInt(dn)` converts an exact integral `decNumber` to `Int`, or returns sentinel values `BADINT`, `BIGEVEN`, or `BIGODD`.
- `decDecap(dn, drop)` removes most-significant digits from a coefficient and recounts leading digits.
- `decBiStr(targ, str1, str2)` compares a string against two same-length per-character alternatives.
- `decNaNs(res, lhs, rhs, set, status)` chooses the NaN source, converts signaling NaNs to quiet NaNs, truncates payloads to context precision, and raises invalid/sNaN status when needed.
- `decStatus(dn, status, set)` converts error statuses into quiet NaN results when appropriate and calls `decContextSetStatus`.
- `decGetDigits(uar, len)` counts significant digits in a `Unit` array, preserving one digit for zero.
- `decNumberShow(dn)` and `decDumpAr(name, ar, len)` are conditional debug/check printing utilities.
- `decCheckOperands`, `decCheckNumber`, and `decCheckInexact`, under `DECCHECK`, validate operands, number representation invariants, and missing-digit conditions on normal inexact results.
- `decMalloc(n)` and `decFree(alloc)`, under `DECALLOC`, wrap allocation with byte accounting and corruption fences, then redefine `malloc` and `free` back to these wrappers.

The chunk also defines the local `resmap[10]` table used by `decSetCoeff` to convert discarded guard digits into canonical residue values for later rounding.

## Control Flow

The chunk begins mid-control-flow in `decUnitAddSub`. It has two similar loops: one where both source arrays contribute to each output unit, and a second where only the remaining source contributes. Both loops normalize `carry` into a base-`DECDPUN` output unit. Compile-time branches specialize the normalization for `DECDPUN == 4`, `DECDPUN == 3`, `DECDPUN <= 2`, and the general division/modulo case. After all units are consumed, a positive carry appends a unit, while a negative carry triggers complement-style borrow handling and a negative return length.

The utility helpers are mostly straight-line operations with fast paths:

- `decTrim` exits quickly for specials, odd least-significant units, and zero. Otherwise it scans trailing zero digits, optionally stops at significant fractional zeros, limits trimming under clamp rules, then calls `decShiftToLeast`.
- `decShiftToMost` and `decShiftToLeast` split into zero-shift, single-unit or whole-unit fast paths, and mixed-unit digit-slicing paths using `powers[]`, `QUOT10`, `D2U`, and `MSUDIGITS`.
- `decSetCoeff` has three main branches: no discard, total discard, and partial discard. Partial discard scans discarded units for sticky residue, extracts the guard digit, maps it through `resmap`, shifts/copies retained coefficient digits, and records inexactness.
- `decApplyRound` first maps `residue` and rounding mode to a `bump` value of `-1`, `0`, or `1`. It special-cases all-nines increment and `1000...` decrement because those alter exponent and may cross overflow or underflow boundaries; ordinary bumps delegate to `decUnitAddSub`.
- `decFinalize` checks subnormal cases before rounding, because final rounding can produce zero or `Nmin`. It then rounds, tests overflow/clamp range, calls `decSetOverflow` if needed, or folds down the exponent by shifting the coefficient when clamping is enabled.
- `decSetSubnormal` either hard-underflows in non-extended subset mode or rescales to Etiny by temporarily adjusting a cloned context and reusing `decSetCoeff` plus `decApplyRound`.
- `decNaNs` implements a priority decision tree: left signaling NaN, right signaling NaN, left quiet NaN, otherwise right NaN. Payload truncation uses `decDecap` after copying enough units.
- Conditional debug/check helpers are compiled only under their feature macros and call into each other for diagnostic display.

## State And Data Effects

The functions in this chunk mutate `decNumber` fields directly:

- Coefficient storage in `lsu[]` is shifted, copied, complemented, rounded, filled with nines, zeroed, or decapitated.
- `digits` is recomputed or set after coefficient changes.
- `exponent` is adjusted to preserve value after digit shifts, incremented/decremented by carry-changing rounding, clamped to Etiny or Emax-derived limits, or cleaned to zero for specials and zeros.
- `bits` is used for sign and special flags; helpers preserve sign where required, set `DECINF`, convert `DECSNAN` to `DECNAN`, or clear sign for subset zero results.
- `status` accumulators receive `DEC_Rounded`, `DEC_Inexact`, `DEC_Overflow`, `DEC_Underflow`, `DEC_Subnormal`, `DEC_Clamped`, `DEC_Invalid_context`, `DEC_Invalid_operation`, `DEC_sNaN`, `DEC_Lost_digits`, and `DEC_Insufficient_storage`.
- `residue` accumulators carry guard/sticky information across coefficient setting and final rounding. Positive values represent discarded positive residue; `-1` is a subtractive sticky residue used by subtraction paths outside this chunk.
- `decMalloc` and `decFree`, when enabled, update global `decAllocBytes` and add/check `DECFENCE` bytes around allocations.

Several helpers require caller-provided storage to be large enough. `decShiftToMost` explicitly assumes no overflow of the destination unit array, and `decSetCoeff` assumes `dn` has room for `set->digits` digits except for internal left-rounding cases where callers arrange enough space.

## Dependencies

This chunk depends on decNumber data structures and constants defined elsewhere, including `decNumber`, `decContext`, `Unit`, `Int`, `uInt`, `eInt`, `ueInt`, `uByte`, `Flag`, `DECNEG`, `DECSPECIAL`, `DECNAN`, `DECSNAN`, `DECINF`, `DEC_NaNs`, `DECNUMMAXP`, `DECNUMMAXE`, `DECNUMMINE`, `DEC_MAX_MATH`, `DEC_MAX_EMAX`, `DEC_MIN_EMIN`, and rounding-mode/status constants.

It also relies on representation macros and tables from outside the chunk:

- Decimal unit layout: `DECDPUN`, `DECDPUNMAX`, `D2U`, `MSUDIGITS`, `QUOT10`, `X10`, and `powers[]`.
- Number predicates and sentinels: `ISZERO`, `decNumberIsNegative`, `decNumberIsInfinite`, `decNumberIsNaN`, `DECUNUSED`, `DECUNRESU`, and `DECUNCONT`.
- Public or earlier-defined helpers: `decNumberZero`, `decNumberCopy`, `decContextSetStatus`, `decCompare`, and the full beginning of `decUnitAddSub`.
- Optional build macros: `DECSUBSET`, `DECCHECK`, `DECTRACE`, `DECVERB`, `DECEXTFLAG`, and `DECALLOC`.
- Allocation packing macros used by `decMalloc`/`decFree`: `UBFROMUI`, `UBTOUI`, `DECFENCE`, and the global `decAllocBytes`.

The chunk is called from many earlier arithmetic APIs in this file. Visible cross-references from earlier code include add/subtract, multiply, divide, quantize/rescale, transcendental functions, normalization/reduction, shifting, scaling, square root, logical operations, and public wrappers that call `decStatus` and `decCheckInexact` after internal operations.

## Risks And Invariants

- The chunk begins inside `decUnitAddSub`, so local variables such as `a`, `b`, `c`, `carry`, `minC`, `maxC`, `clsu`, `alsu`, `alength`, `m`, `add`, and `est` are initialized before this range. Correctness of the visible loops depends on those earlier setup invariants.
- Carry normalization is sensitive to signed arithmetic and C division semantics. The code avoids negative remainder behavior by making negative carries positive before division in several branches.
- `DECDPUN` compile-time specialization is central. Changes to unit size, `powers[]`, or `QUOT10` assumptions can break digit slicing, carry estimates, and residue extraction.
- `decTrim` must not strip the last digit and must honor clamp limits. Over-trimming would change the representable exponent or erase significant zeros.
- `decShiftToMost` assumes the caller provided enough coefficient storage; no local bounds check protects the target writes.
- `decSetCoeff` intentionally supports `set->digits <= 0` for internal quantize/subnormal paths. That unusual contract is easy to violate if reused by new callers.
- Residue values are semantic, not arbitrary integers. `decApplyRound` expects the exact residue categories documented in its header, including the special `-1` subtractive case.
- Rounding all nines or decrementing `1000...` changes exponent and can trigger overflow or subnormal status inside `decApplyRound`, before `decFinalize` performs its usual range checks.
- `decFinalize` must check subnormal status before applying final rounding. Reordering would mishandle `Nmin`, zero, and negative-residue boundary cases.
- `decSetOverflow` treats zero specially as clamp-only, not magnitude overflow. Calling it for zero with the wrong exponent assumptions could silently clamp rather than produce infinity or max finite.
- `decSetSubnormal` clones and mutates a context. The adjusted `workset.digits` may be less than one by design, matching the internal `decSetCoeff` contract.
- `decGetInt` contains explicit compile-time checks for exponent range assumptions and uses sentinel values that must not collide with valid integer results.
- `decNaNs` truncates payloads by copying whole units and then decapitating most-significant digits. This preserves low-order payload digits; any caller expecting a different payload policy needs to resolve the surrounding specification.
- `decStatus` may not return because `decContextSetStatus` can raise traps; callers must release resources before invoking it.
- Debug/check functions print directly to stdout and can call validation/display helpers recursively. They are guarded by macros but affect diagnostics in checking builds.
- `DECALLOC` redefines `malloc` and `free` after the wrapper definitions. Code following this point in the translation unit will use the accountable wrappers, so placement is intentional.

## Unresolved Cross-Chunk References

- The declaration, setup, and first half of `decUnitAddSub` are before line 6370. The visible carry/borrow completion should be read with that earlier setup.
- The public entry points and most callers that establish `residue`, allocate result storage, and later call `decStatus`/`decCheckInexact` are outside this chunk.
- Definitions of representation macros, status constants, rounding modes, sentinels, and the `powers[]` table are outside this range.
- `decCompare`, used by `decFinalize` for the `Nmin` boundary, is defined earlier and only its return contract is visible through use here.
- `decNumberZero`, `decNumberCopy`, and `decContextSetStatus` are defined elsewhere; this chunk relies on their side effects.
- The optional behavior under `DECSUBSET`, `DECCHECK`, `DECTRACE`, `DECEXTFLAG`, and `DECALLOC` depends on build configuration outside this chunk.
- The end of file after line 8137 is not included, so any later macro cleanup or remaining translation-unit behavior after the `DECALLOC` redefinitions is unresolved here.

