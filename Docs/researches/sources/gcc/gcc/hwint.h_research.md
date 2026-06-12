# Research: sources/gcc/gcc/hwint.h

## Purpose
Defines host-width integer types, formatting helpers, bit-manipulation primitives, sign/zero extension helpers, and overflow-aware arithmetic utilities for GCC's `HOST_WIDE_INT` abstraction.

## Important APIs/data structures
- Host-width macros: `HOST_BITS_PER_*`, `HOST_WIDE_INT`, `HOST_WIDE_INT_C`, `HOST_WIDE_INT_MIN/MAX`, `HOST_WIDEST_FAST_INT`.
- Print-format macros: `HOST_WIDE_INT_PRINT_*`, `HOST_SIZE_T_PRINT_*`, `fmt_size_t`, and C99 fallback `PRI*64` definitions.
- Bit/log helpers: `least_bit_hwi`, `pow2_or_zerop`, `pow2p_hwi`, `clz_hwi`, `ctz_hwi`, `ffs_hwi`, `popcount_hwi`, `floor_log2`, `ceil_log2`, `exact_log2`, `ctz_or_zero`.
- Extension/arithmetic helpers: `sext_hwi`, `zext_hwi`, `abs_hwi`, `absu_hwi`, `add_hwi`, `mul_hwi` with overflow out-parameter, `add_sat_hwi`, `mul_sat_hwi`.
- External non-inline declarations: `gcd`, `pos_mul_hwi`, `mul_hwi`, `least_common_multiple`, `reflect_hwi`.

## Control flow
The header resolves host integer choices with preprocessor logic, then defines mostly inline operations. Modern compilers use builtins for bit scans, popcount, and overflow detection; older compilers fall back to out-of-line implementations declared here and defined in `hwint.cc`. Arithmetic helpers choose fast builtin overflow detection when available and otherwise compute overflow manually.

## Dependencies
- Depends on configuration macros such as `SIZEOF_LONG`, `INT64_T_IS_LONG`, `USE_LONG_LONG_FOR_WIDEST_FAST_INT`, and `GCC_VERSION`.
- Uses builtins like `__builtin_clzl`, `__builtin_add_overflow`, and checking assertions.

## Integration points
- Foundational throughout GCC for any code that needs host-sized integer math or consistent formatting.
- `hard-reg-set.h` depends on `HOST_WIDEST_FAST_INT` and bit helpers from this header.
- The `%wd` formatting support is tied to the `__gcc_host_wide_int__` typedef contract.

## Risks
- The abstraction assumes `HOST_WIDE_INT` is always 64 bits; exotic hosts that violate config assumptions fail at compile time.
- `sext_hwi` has a fast path that intentionally relies on implementation-defined behavior, guarded by the assumption that GCC's supported hosts behave as expected.
- There are two distinct `mul_hwi` APIs: the inline overflow-reporting overload here and the asserting two-argument function declared here and defined in `hwint.cc`; callers need to pick the right contract.

## Test/build signals
- No dedicated selftests.
- The header is heavily exercised by nearly all GCC builds; configuration mismatches usually surface immediately through typedef, builtin, or format-macro failures.
