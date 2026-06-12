# Research: sources/gcc/gcc/hwint.cc

## Purpose
Implements non-inline arithmetic helpers for `HOST_WIDE_INT`, plus compatibility fallbacks for bit-count/log functions when bootstrapping with very old compilers.

## Important APIs/data structures
- Legacy fallback functions under `#if GCC_VERSION < 3004`: `floor_log2`, `ceil_log2`, `exact_log2`, `ctz_hwi`, `clz_hwi`, `ffs_hwi`, `popcount_hwi`.
- Always-built arithmetic helpers: `gcd`, `pos_mul_hwi`, `mul_hwi`, `least_common_multiple`, `reflect_hwi`.

## Control flow
The old-compiler fallback path implements bit operations with explicit shifting/loops. The common arithmetic path uses absolute values, Euclid's algorithm for GCD, checked positive multiplication in `pos_mul_hwi`, signed-case dispatch in `mul_hwi`, and a simple bit-reversal loop in `reflect_hwi`.

## Dependencies
- Includes `config.h`, `system.h`, and `coretypes.h`.
- Relies on declarations and inline helpers from `hwint.h`, including `pow2p_hwi`, `least_bit_hwi`, `abs_hwi`, `HOST_WIDE_INT_MAX`, and checking assertions.

## Integration points
- Backend and middle-end code use these helpers for integer arithmetic that must be host-width aware and overflow-checked.
- The file complements `hwint.h`: modern compilers use many inline forms from the header while keeping these out-of-line helpers available.

## Risks
- `mul_hwi` and `pos_mul_hwi` assert on overflow rather than reporting it, so callers must only use them where overflow is a hard invariant violation.
- `reflect_hwi` trusts the provided `bitwidth`; values larger than the host width will still iterate mechanically but may not match caller intent.
- The legacy fallback section is unlikely to get much real-world exercise now, so regressions there may go unnoticed.

## Test/build signals
- No selftests in this file.
- Build signal comes from broad compiler use of `gcd`, `mul_hwi`, and related helpers, plus conditional compilation for ancient bootstrap compilers.
