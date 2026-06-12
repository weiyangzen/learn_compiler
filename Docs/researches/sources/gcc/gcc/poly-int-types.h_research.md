# Research: sources/gcc/gcc/poly-int-types.h

## Purpose
`poly-int-types.h` is a thin convenience layer over `poly_int`. It defines the canonical polynomial integer typedefs used by GCC and supplies byte/bit/vector helper macros that encode common, safe transformations for polynomial sizes.

## Important APIs/data structures
- Typedefs:
  - `poly_uint16`
  - `poly_int64`
  - `poly_uint64`
  - `poly_offset_int`
  - `poly_wide_int`
  - `poly_wide_int_ref`
  - `poly_widest_int`
- Macros:
  - `bits_to_bytes_round_down`
  - `bits_to_bytes_round_up`
  - `num_trailing_bits`
  - `round_down_to_byte_boundary`
  - `round_up_to_byte_boundary`
  - `vector_element_size`
  - `vector_unroll_factor`
  - `MACRO_INT`

## Control flow
- There is no runtime control flow; the file is compile-time adaptation only.
- The helper macros are all wrappers around operations defined in [`poly-int.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/poly-int.h), especially `force_align_*`, `force_get_misalignment`, and `exact_div`.
- `MACRO_INT` conditionally collapses a polynomial integer to a constant only when `NUM_POLY_INT_COEFFS == 1`, preserving compatibility with legacy target macros.

## Dependencies
- Depends on the `poly_int` template and related coefficient types such as `offset_int`, `wide_int`, and `widest_int`.
- Relies on preexisting target constants/macros like `NUM_POLY_INT_COEFFS` and `BITS_PER_UNIT`.

## Integration points
- Serves as the idiomatic type alias layer for target and middle-end code that wants polynomial sizes without spelling out the full template.
- The byte/bit helpers are intentionally specialized for mode sizes and vector sizes, making this file a bridge between target descriptions and generic `poly_int` math.
- `MACRO_INT` is explicitly described as a compatibility shim for target macros until they become hooks.

## Risks
- Because most facilities are macros, callers get no type-scoped namespace protection and can misuse them in contexts where the documented invariants do not hold.
- Several helpers rely on comments that explain why `to_constant()` or alignment operations are safe. If those invariants stop holding, failures may be assertion-driven rather than gracefully diagnosed.
- `MACRO_INT` hides a compile-time mode switch based on `NUM_POLY_INT_COEFFS`, so code using it may behave differently across targets.

## Test/build signals
- The file is small enough that most validation comes from successful compilation of consumers and the assertions inside `poly-int` operations.
- No local tests exist here.
- The comments explicitly state safety assumptions for each macro, which act as build-time review signals for future callers.
