# Research: sources/gcc/gcc/double-int.h

## Purpose
`double-int.h` declares the `double_int` POD type and its public API. It defines GCC's two-host-word integer abstraction, including constructors, arithmetic and logical operations, signedness-sensitive comparisons, precision management, conversion helpers, and integration hooks for GCC's `wi` integer framework.

## Important APIs/Data Structures
- `struct double_int` stores `unsigned HOST_WIDE_INT low` and `HOST_WIDE_INT high`.
- Static constructors: `from_uhwi`, `from_shwi`, `from_pair`, and `from_buffer`.
- Range/precision helpers: `mask`, `max_value`, `min_value`, `ext`, `zext`, and `sext`.
- Arithmetic and logic APIs: mutating operators, non-mutating operators, overflow-aware variants, division/modulo families, shifts, rotates, `set_bit`, `trailing_zeros`, and `multiple_of`.
- Comparison/query APIs: `fits_*`, `is_zero`, `is_one`, `is_minus_one`, `is_negative`, `cmp`, `ucmp`, `scmp`, relation predicates, and `max`/`min` families.
- Inline constants/macros: `HOST_BITS_PER_DOUBLE_INT`, `double_int_zero`, `double_int_one`, and related small literals.
- Integration hooks: `dump_double_int`, optional GMP conversion declarations, and `wi::int_traits<double_int>`.

## Control Flow
- This header is a mix of declarations and small inline definitions.
- Lightweight operations such as constructors from host words, prefix increment/decrement, bitwise operators, simple conversions, equality checks, and `popcount` are inlined for low call overhead.
- Most heavier operations are declared here and implemented in `double-int.cc`.
- `wi::int_traits<double_int>` tells the generic wide-int subsystem how to decompose a `double_int` into one or two host words.

## Dependencies
- Depends on GCC host-integer facilities and the `wi` integer framework.
- The optional GMP conversion declarations are excluded in generator builds via `#ifndef GENERATOR_FILE`.
- Uses host-width macros such as `HOST_BITS_PER_WIDE_INT` and helper routines like `popcount_hwi`.

## Integration Points
- Serves as the public API boundary for callers doing two-word arithmetic.
- The `wi::int_traits` specialization lets generic wide-int code treat `double_int` as a first-class integer backend.
- The GMP conversion declarations support interoperability with arbitrary-precision integer representations when generator builds are not involved.

## Risks
- The header explicitly warns that callers must not rely on the internal two-word layout as a long-term ABI guarantee.
- Signedness is not encoded in the representation; callers must pass or choose the correct signed/unsigned API and apply `ext` when operating at narrower logical precision.
- Because the type is intentionally POD, the design avoids constructors/destructors that would otherwise enforce invariants automatically.

## Test/Build Signals
- No tests are embedded in the header.
- The mix of inline definitions and declarations gives strong compile-time coverage when integer utility interfaces change.
- The `wi::int_traits` specialization is a key build signal: changes in the wide-int framework would surface here quickly.
