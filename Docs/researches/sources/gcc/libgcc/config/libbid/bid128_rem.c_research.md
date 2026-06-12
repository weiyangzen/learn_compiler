# Research: sources/gcc/libgcc/config/libbid/bid128_rem.c

## Purpose
This file implements `bid128_rem`, the decimal128 remainder operation. It computes the IEEE-style remainder after division, including ties-to-even quotient selection, sign adjustment, and all required special-case behavior for NaNs, infinities, and zero divisors.

## Important APIs/data structures
The exported API is `bid128_rem`. Internally it uses unpacked coefficients `CX` and `CY`, quotient/remainder temporaries `CQ` and `CR`, scaling temporaries such as `CXS`, and wide products in `UINT256`. The function also relies on signed exponent differences, an estimated decimal-digit table, and division helpers from `bid_div_macros.h`.

## Control flow
The routine forces the decimal floating environment to round-to-nearest for its internal quotient selection with `DFP_INIT_ROUNDMODE`. It then unpacks operands, resolving NaNs, infinities, and zero-divisor cases early, raising invalid where required. For small exponent differences (`diff_expon <= 0`) it can scale the divisor once, compare magnitudes, divide once with `__div_128_by_128`, and then fold the remainder to the nearest-even convention by checking whether `2*remainder` exceeds the divisor or ties with an odd quotient. For larger exponent gaps it iteratively scales the dividend coefficient by powers of ten, repeatedly divides by the divisor coefficient, and stops early if the remainder becomes zero. The final remainder is then possibly reflected around the divisor according to the same nearest-even rule, and repacked with the divisor’s exponent.

## Dependencies
This file includes `bid_div_macros.h` instead of plain `bid_internal.h`, signaling a dependency on division-specific helpers and likely indirect inclusion of the broader BID runtime definitions. It uses `unpack_BID128_value`, `get_BID128_very_fast`, `__div_128_by_128`, wide multiply helpers, `power10_table_128`, `estimate_decimal_digits`, and the decimal floating-point round-mode save/restore macros.

## Integration points
`bid128_rem` is a runtime arithmetic primitive that higher-level `%`-style decimal operations can call. Because it temporarily changes the decimal rounding mode and then restores it, it also integrates with the runtime’s floating-point environment conventions. Its remainder tie-breaking must remain aligned with division/rounding code elsewhere in libbid.

## Risks
There are two main sources of fragility: special-case handling around infinities and zero, and the scaled division loop used for large exponent differences. The iterative path mixes digit estimation with table lookups and repeated 128-bit division, so a small miscalculation in `scale` or `diff_expon` would skew the quotient and therefore the remainder. The explicit round-mode manipulation is another risk because incorrect restoration would leak state outside the function.

## Test/build signals
The dedicated inclusion of `bid_div_macros.h` is the clearest build signal that this file depends on the shared division backend rather than standalone arithmetic helpers. There are no inline tests. Good regression inputs would include exact divisibility, tie cases where quotient parity matters, huge exponent mismatches that force the iterative loop, remainder of finite by infinity, and invalid cases like `Inf % y` or `x % 0`.
