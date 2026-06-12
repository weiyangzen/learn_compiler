# Research: sources/gcc/gcc/fortran/simplify.cc

## Purpose

`simplify.cc` is the Fortran front end's compile-time intrinsic evaluator. It attempts to fold intrinsic calls into constant `gfc_expr` results, validates range/kind constraints while doing so, and returns either a replacement constant expression, `NULL` when folding is not possible, or the sentinel `&gfc_bad_expr` when it emitted an error and the caller must stop simplification.

The file covers scalar numeric/logical/string intrinsics, array transformational intrinsics, kind conversion, IEEE inquiry folding, and helper routines for constant array handling. At nearly 10k lines, it is one of the front end's central semantic folding layers rather than a narrow utility file.

## Important APIs and Data Structures

- `gfc_expr`: the dominant IR node manipulated everywhere in the file. The implementation branches heavily on `expr_type`, `ts.type`, `ts.kind`, `rank`, `shape`, `where`, and the `value.*` union.
- `gfc_constructor`: used to walk and rebuild constant array constructors via `gfc_constructor_first`, `gfc_constructor_next`, `gfc_constructor_lookup_expr`, and `gfc_constructor_append_expr`.
- `gfc_bad_expr`: static sentinel used to distinguish "hard error already diagnosed" from "not simplifiable".
- `range_check(gfc_expr*, const char*)`: post-processing helper that runs `gfc_range_check`, emits diagnostics for overflow/underflow/NaN/range failures, frees bad results, and converts failure into `&gfc_bad_expr`.
- `get_kind(bt, gfc_expr*, const char*, int)`: validates optional KIND arguments, requiring initialization expressions and checking them with `gfc_extract_int` and `gfc_validate_kind`.
- `gfc_convert_mpz_to_unsigned` / `gfc_convert_mpz_to_signed`: low-level integer bit-pattern conversion helpers using GMP `mpz_t`; both assume two's-complement width semantics and assert range invariants when `flag_range_check` is enabled.
- Constant-array helpers:
  - `is_constant_array_expr`
  - `gfc_is_constant_array_expr`
  - `gfc_is_size_zero_array`
- Transformational infrastructure:
  - `init_result_expr`
  - `compute_dot_product`
  - `transformational_result`
  - `simplify_transformation_to_scalar`
  - `simplify_transformation_to_array`
  - `simplify_transformation`
  - `transformational_op` function pointer typedef
- Conversion dispatch:
  - `gfc_convert_constant`
  - `gfc_convert_char_constant`
- IEEE dispatch:
  - `matches_ieee_function_name`
  - `gfc_simplify_ieee_functions`

The file also depends heavily on GNU multiprecision types and routines:

- `mpz_t` for integers and shape arithmetic.
- `mpfr_t` for real folding.
- `mpc_t` for complex folding.

## Control Flow

The file follows a repeated folding pattern:

1. Validate preconditions.
   Most public `gfc_simplify_*` entry points first require constant arguments, constant optional KIND/DIM/MASK expressions, valid shapes, or kind compatibility. Failing these checks usually returns `NULL` so the original intrinsic call survives until runtime lowering.

2. Build a result expression of the correct Fortran type/kind/rank.
   Helpers such as `gfc_get_constant_expr`, `gfc_get_array_expr`, `transformational_result`, and `init_result_expr` allocate an output container before actual folding.

3. Perform typed arithmetic or structural transformation.
   Scalar intrinsics call arithmetic helpers such as `gfc_add`, `gfc_multiply`, `gfc_and`, `gfc_or`, trigonometric conversion helpers, or dedicated conversion functions. Array intrinsics traverse constructors directly and rebuild result constructors element by element.

4. Range-check and normalize errors.
   Many paths finish with `range_check`, while conversion helpers and array rebuilders explicitly free intermediate nodes and return `&gfc_bad_expr` or `NULL` according to whether a diagnostic was emitted.

The array-transformation path is the clearest internal pipeline:

- `simplify_transformation` is the public helper used by reductions such as `ALL`, `ANY`, `COUNT`, `SUM`, `PRODUCT`, and similar routines.
- It first accepts only constant arrays or statically size-zero arrays, plus constant `DIM` and constant or constant-array `MASK`.
- `transformational_result` allocates either a scalar result or an array result with rank `array->rank - 1` and prebuilds constructor slots.
- `init_result_expr` seeds that result with the identity/extreme value required by the reduction.
- For scalar reductions, `simplify_transformation_to_scalar` linearly walks the array constructor and optional mask constructor.
- For dimensional reductions, `simplify_transformation_to_array` materializes indexed vectors of source/result elements, computes source and destination strides from `shape`, and manually simulates a nested loop over the reduced dimension.

Representative specialized flows visible in the file:

- `compute_dot_product` copies constructor elements, optionally conjugates complex left operands, and accumulates logical or numeric results.
- `gfc_convert_constant` performs a two-stage dispatch: first by source/destination basic type to choose a conversion function pointer, then by expression form (`EXPR_CONSTANT` vs `EXPR_ARRAY`) to fold scalar values or recursively rebuild constant arrays.
- `gfc_simplify_ieee_functions` dispatches by function name text rather than a dedicated enum, including renamed generic handling through `sym->generic`.

## Dependencies

Direct includes show the file sits at the intersection of parsing, semantics, arithmetic folding, intrinsic metadata, target layout, constructor handling, and compiler version reporting:

- `gfortran.h`
- `arith.h`
- `intrinsic.h`
- `match.h`
- `target-memory.h`
- `constructor.h`
- `version.h`
- GCC platform headers such as `config.h`, `system.h`, `coretypes.h`, and `tm.h`

Operational dependencies inferred from symbol usage:

- Expression allocation/copy/free: `gfc_get_*_expr`, `gfc_copy_expr`, `gfc_free_expr`.
- Constant evaluation helpers: `gfc_is_constant_expr`, `gfc_simplify_expr`, `gfc_reduce_init_expr`.
- Shape/array helpers: `gfc_array_size`, `gfc_get_shape`, `gfc_copy_shape`, `gfc_copy_shape_excluding`.
- Arithmetic/conversion primitives: `gfc_add`, `gfc_multiply`, `gfc_or`, `gfc_and`, and a wide family of `gfc_*2*` conversion routines.
- Diagnostics and invariants: `gfc_error`, `gfc_internal_error`, `gcc_assert`, `gcc_unreachable`, `GCC_DIAGNOSTIC_PUSH_IGNORED`.
- Global compiler state: `flag_range_check`, `flag_max_array_constructor`, `gfc_init_expr_flag`, `gfc_current_locus`, default kind globals, and kind tables such as `gfc_integer_kinds`, `gfc_unsigned_kinds`, and `gfc_real_kinds`.

## Integration Points

- Intrinsic resolution: the many `gfc_simplify_*` entry points are clearly designed to be called after name/type resolution has already identified a specific intrinsic implementation. The file header explicitly states callers have already decided the call "is really supposed to be the intrinsic."
- Constant-expression semantics: the file is part of initialization-expression and specification-expression evaluation. `get_kind` explicitly requires initialization expressions for KIND arguments, and `is_constant_array_expr` may force parameter-array simplification with `gfc_simplify_expr`.
- Array constructor normalization: `is_constant_array_expr` may call `gfc_reduce_init_expr` to expand constructors when expression folding or constructor-size limits permit it.
- Front end diagnostics: this file emits end-user compile-time errors for invalid kinds, range failures, NaN results, and unsupported character conversions.
- Target/runtime model awareness: integer bit conversions and storage/size style intrinsics depend on target width assumptions exposed through kind tables and `BITS_PER_UNIT`.
- IEEE module folding: `gfc_simplify_ieee_functions` integrates with IEEE module symbol binding by checking symbol names and generic aliases.

## Risks

- Sentinel-based error protocol is easy to misuse. Callers must distinguish `NULL` from `&gfc_bad_expr`; confusing the two would silently lose diagnostics or incorrectly keep invalid runtime calls alive.
- Memory ownership is delicate. Many arithmetic helpers consume operands, so helpers such as `compute_dot_product` must defensively copy expressions before calling them. A missed copy would become a use-after-free or double-free bug.
- Array transformation logic manually computes extents and strides with plain `int` temporaries after obtaining shapes from `mpz_t`. Large constant constructors can therefore hit truncation or overflow risks even though shape storage itself is multiprecision.
- `gfc_convert_mpz_to_unsigned` and `gfc_convert_mpz_to_signed` encode two's-complement assumptions explicitly. Any target model mismatch would corrupt constant folding for edge-case bit intrinsics.
- `is_constant_array_expr` mutates input expressions by forcing simplification or constructor expansion. That is efficient, but it means this helper is not a pure predicate.
- IEEE support folding is intentionally optimistic: `simplify_ieee_support` returns `.true.` whenever the module is available, and the comment admits partial support is not modeled yet.
- Name-based IEEE dispatch through `matches_ieee_function_name` relies on prefix matching via `strncmp`; it assumes the symbol namespace guarantees no misleading longer names with the same prefix.

## Test/Build Signals

- Compile-time diagnostic paths are first-class behavior here. Good tests should cover overflow, underflow, NaN, invalid KIND, invalid character conversion, and out-of-range bit operations to confirm the `&gfc_bad_expr` path is exercised.
- The file is built under GCC's warning regime and already contains a localized `-Warray-bounds` suppression inside the dimensional reduction loop. That is a signal that the stride/count logic is subtle and worth regression coverage.
- Assertion use is significant:
  - `gcc_assert` checks signed/unsigned bit-range invariants when range checking is enabled.
  - `gcc_unreachable` marks impossible type cases in result initialization and arithmetic dispatch.
  Debug builds should catch logic regressions here earlier than release builds.
- The presence of `version.h` and `gfc_simplify_compiler_version` / `gfc_simplify_compiler_options` means some folding behavior is build-configuration-sensitive, not just source-sensitive.
- Since many paths depend on global flags such as `flag_range_check`, `flag_max_array_constructor`, and `gfc_init_expr_flag`, tests need both nominal folding coverage and configuration-sensitive coverage.
