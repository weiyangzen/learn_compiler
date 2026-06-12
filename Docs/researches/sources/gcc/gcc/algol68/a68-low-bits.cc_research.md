# Research: sources/gcc/gcc/algol68/a68-low-bits.cc

## Purpose
`a68-low-bits.cc` lowers Algol 68 `BITS` family operations into GCC GENERIC trees. It covers skip values, width/max queries, conversions to and from integers, logical bit operations, shifts, element access, subset checks, and mutating/test helpers for numbered bits.

## Important APIs and data structures
- `a68_get_bits_skip_tree`: returns zero-valued skip for a specific `BITS` mode.
- `a68_bits_width`, `a68_bits_maxbits`: expose size and max-bitmask properties from GCC type metadata.
- `a68_bits_bin`, `a68_bits_abs`: implement `BIN`/`ABS` semantics, including strict-vs-GNU behavior selected by `OPTION_STRICT(&A68_JOB)`.
- Logical operators: `a68_bits_not`, `a68_bits_and`, `a68_bits_ior`, `a68_bits_xor`.
- Positional helpers: `a68_bits_elem`, `a68_bits_set`, `a68_bits_clear`, `a68_bits_test`.
- Comparison helpers: `a68_bits_eq`, `a68_bits_ne`, `a68_bits_subset`, `a68_bits_shift`.
- Core representation is plain GCC integral `tree` values of the mode-specific `CTYPE(m)`.

## Control flow
- Most helpers are thin wrappers over `fold_build*` or `fold_convert` and produce expression trees without introducing scopes.
- `a68_bits_bin` and `a68_bits_abs` branch on strict-mode option bits to either preserve GNU two's-complement behavior or produce skip/error-like results.
- `a68_bits_elem` computes a one-based bit position from the left side of the value, optionally prepends bounds-check logic that calls `A68_LIBCALL_BITSBOUNDSERROR`, and returns a `BOOL`.
- `a68_bits_shift` saves operands once, computes left or right shifts based on the sign of `shift`, and yields zero when `ABS(shift)` is at least the bit width.
- `a68_bits_set`, `a68_bits_clear`, and `a68_bits_test` are range-checked locally with conditional expressions; out-of-range positions become no-op or `FALSE` rather than runtime failures.

## Dependencies
- GCC tree folding/building interfaces from `tree.h`, `fold-const.h`, and `convert.h`.
- Front-end globals and helpers from `a68.h`, including `CTYPE`, scalar type globals, option flags, source-location helpers, and runtime-libcall construction.

## Integration points
- Consumed by operator lowering code when Algol builtins or parsed operators require `BITS` semantics.
- Shares option state with language initialization in `a68-lang.cc`, especially strict mode and bounds-checking flags.
- Runtime failure paths route through `a68_build_libcall`, tying this file to the Algol runtime support library.

## Risks
- `a68_bits_elem` interprets positions differently from `set`/`clear`/`test`: element access counts from the most significant side while mutators count from the least significant side, so callers must match the intended Algol operator semantics.
- Strict mode in `a68_bits_abs` returns `a68_get_int_skip_tree(m)` while using `type = CTYPE(m)` internally; the cross-family mode coupling relies on paired `INT`/`BITS` mode conventions.
- Shift behavior explicitly zeroes oversized shifts instead of relying on target C semantics, so any caller expecting hardware-style masked shifts would differ.

## Test/build signals
- Build-time expectations are guarded by `gcc_unreachable` for unsupported modes and by typed `fold_build*` construction.
- Runtime checking signal comes from optional calls to `A68_LIBCALL_BITSBOUNDSERROR`.
- No direct unit tests live here; signal quality comes from whether the generated trees type-check and fold cleanly during GCC GENERIC/GIMPLE lowering.
