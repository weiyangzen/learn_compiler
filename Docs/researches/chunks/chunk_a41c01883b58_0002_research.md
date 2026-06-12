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
