# Research: sources/gcc/gcc/double-int.cc

## Purpose
`double-int.cc` implements fixed-width two-word integer arithmetic used by GCC constant folding and integer utilities. It provides arithmetic, division with multiple rounding modes, precision extension/truncation, shifts/rotates, comparisons, bit operations, and buffer decoding for values wider than a single host word but still host-dependent in width.

## Important APIs/Data Structures
- Low-level helpers implement the arithmetic engine: `add_double_with_sign`, `neg_double`, `mul_double_wide_with_sign`, `div_and_round_double`, `lshift_double`, `rshift_double`, `encode`, and `decode`.
- High-level `double_int` methods implemented here include construction helpers like `from_buffer`, range helpers `mask`, `max_value`, `min_value`, precision helpers `ext`/`zext`/`sext`, arithmetic operators and overflow-aware variants, division/modulo families, shift/rotate families, comparisons, and extrema helpers.
- The representation is the `double_int` pair `(high, low)` defined in the header; this file supplies most non-inline behavior for that type.
- Rounding behavior for division/modulo follows tree codes such as `TRUNC_DIV_EXPR`, `FLOOR_DIV_EXPR`, `CEIL_DIV_EXPR`, `ROUND_DIV_EXPR`, and `EXACT_DIV_EXPR`.

## Control Flow
- Low-level operations first normalize or decompose the two-word values. For multiplication and division, the code expands values into smaller base digits and performs schoolbook multiplication or Knuth-style long division.
- Overflow-aware signed operations compute both the numerical result and a boolean overflow flag, rather than trapping.
- Division flows through `div_and_round_double`, which handles divide-by-zero overflow marking, signed-to-unsigned normalization, quotient generation, rounding-mode adjustment, and final remainder recomputation.
- Precision-sensitive operations such as `ext`, `zext`, `sext`, and the bounded shift/rotate family explicitly mask or sign-extend bits beyond the requested precision.
- Comparison helpers dispatch between signed and unsigned orderings through `cmp`, `ucmp`, and `scmp`.

## Dependencies
- Depends on host-width target configuration from `tm.h`, including endianness and unit sizes.
- Uses `tree.h` for division/modulo tree-code constants.
- Tied to GCC integer utility helpers such as `popcount_hwi`, `ctz_hwi`, and host-wide integer macros.

## Integration Points
- Used by GCC constant folding and any subsystem that needs a simple, POD-style integer wider than `HOST_WIDE_INT` but lighter than arbitrary-precision `wide_int`/GMP at the call site.
- `from_buffer` integrates with target byte and word endianness when reconstructing constants from serialized memory representations.
- The division API mirrors tree rounding semantics, making it suitable for folding language-level integer operations.

## Risks
- This type is host-dependent and capped at `2 * HOST_BITS_PER_WIDE_INT`; clients must not assume target-independent arbitrary precision.
- Many comparison and division operations require callers to canonicalize operands with `ext` when using a logical precision smaller than the full representation. Missing that precondition yields silently wrong signedness-sensitive results.
- Shift and divide code contain many edge-case branches for counts beyond host width, negative counts in bounded helpers, and sign extension; these are classic miscompile risk areas.
- Division by zero is reported via overflow status rather than a separate error channel, so callers must examine the flag when using the overflow-aware API.

## Test/Build Signals
- No explicit selftests are present in this file.
- The implementation is heavily used by integer-folding paths, so regressions typically surface during broad compiler testing even without local unit tests.
- The code contains `gcc_assert` checks for representation assumptions such as buffer length bounds and shift preconditions.
