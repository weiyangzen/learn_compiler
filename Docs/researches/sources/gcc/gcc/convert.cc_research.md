# Research: sources/gcc/gcc/convert.cc

## Purpose

`convert.cc` implements GCC's language-independent tree-level conversion helpers. It translates expressions between pointer, integer, real, complex, fixed-point, and vector types while trying to preserve semantics, fold constants when allowed, and reject impossible or dangerous conversions with diagnostics.

## Important APIs and Data Structures

- `convert_to_pointer`, `convert_to_pointer_maybe_fold`: convert pointer-like and integer-like trees into a target pointer type, including address-space-aware conversions via `ADDR_SPACE_CONVERT_EXPR`.
- `convert_to_real`, `convert_to_real_maybe_fold`: convert trees to floating-point types and opportunistically rewrite some math builtin patterns to narrower or more suitable forms.
- `convert_to_integer`, `convert_to_integer_maybe_fold`: the largest conversion path; handles widening, truncation, narrowing through arithmetic, float-to-int lowering, and sanitizer-aware behavior.
- `convert_to_complex`, `convert_to_complex_maybe_fold`: build or reshape `COMPLEX_EXPR` values from scalar or complex inputs.
- `convert_to_fixed`: handles fixed-point targets, including special-casing zero and one constants.
- `convert_to_vector`: only permits bitwise reinterpretation when source and destination sizes match.
- `preserve_any_location_wrapper`: re-wraps folded constants with source locations so diagnostics and location fidelity survive conversions.
- Internal helpers `convert_to_pointer_1`, `convert_to_real_1`, `convert_to_integer_1`, `convert_to_complex_1`, and `do_narrow` carry the actual policy logic.

The file operates entirely on GCC `tree` nodes and `enum tree_code` classifications rather than backend RTL.

## Control Flow

Each public `convert_to_*` entry point delegates to a private helper, usually with a `fold_p` or `dofold` flag that controls whether newly built trees are folded immediately. The helpers first short-circuit obvious cases such as identical types or `COMPOUND_EXPR` wrappers, then dispatch on the input type class.

`convert_to_integer_1` is the central path. It validates completeness, tries builtin-specific rewrites like `round`/`floor`/`rint` to integer-returning builtins, then handles type-class-specific lowering. Its truncation logic can push narrowing through arithmetic, comparisons, conditionals, and nested conversions via `do_narrow`, but it avoids transformations that could hide signed-overflow sanitizer checks or introduce undefined overflow.

`convert_to_real_1` similarly recognizes some math builtin patterns and can rewrite casts around operations like `sqrt` when optimization flags make it safe. Pointer and aggregate inputs are rejected with explicit diagnostics.

`convert_to_pointer_1` distinguishes pointer/reference inputs from integer-like inputs and uses `ADDR_SPACE_CONVERT_EXPR` when address spaces differ. `convert_to_complex_1` either builds a new complex value from scalar input or reconstructs real and imaginary parts from an existing complex expression. `convert_to_vector` is intentionally narrow and only emits `VIEW_CONVERT_EXPR` when bit sizes match.

The file ends with `CHECKING_P` selftests that specifically verify `convert_to_integer_maybe_fold` preserves location wrappers and returns appropriately typed constants.

## Dependencies

- Includes `tree.h`, `fold-const.h`, `stor-layout.h`, `builtins.h`, `langhooks.h`, and `attribs.h` for tree construction, folding, type queries, and builtin classification.
- Consults optimization and semantics flags such as `optimize`, `flag_unsafe_math_optimizations`, `flag_errno_math`, `flag_rounding_math`, `flag_trapping_math`, and sanitizer flags.
- Uses UBSan/ASan-related hooks via `ubsan.h` and `asan.h`, specifically float-cast instrumentation.
- Depends on target and language hooks for type selection, runtime builtin availability, and address-space behavior.

## Integration Points

- The declarations in `convert.h` expose these helpers to front ends and middle-end code that need canonical tree conversions.
- The routines sit on the boundary between parsing/gimplification and later middle-end simplification: they build trees that other folders and optimizers consume.
- Sanitizer instrumentation is inserted directly in conversion paths, so conversion decisions affect emitted checks as well as resulting tree shape.
- Because many rewrites use builtin identities and target hooks, this file influences both language semantics and optimization quality across the compiler.

## Risks

- The narrowing rules in `convert_to_integer_1` are subtle; an incorrect transformation could silently change overflow, signedness, or trap behavior.
- Math builtin rewrites are heavily conditioned on flags like `-funsafe-math-optimizations`, `-fmath-errno`, and trapping behavior. Missing a guard would cause wrong-code rather than a simple compile-time error.
- Location-wrapper preservation is easy to regress because many paths fold constants; losing wrappers would degrade diagnostics and source mapping.
- Vector and pointer conversions rely on exact size and address-space rules. Relaxing these checks would make invalid reinterpretations appear legal.

## Test/Build Signals

- The file contains in-file selftests under `CHECKING_P`, centered on constant folding and location-wrapper preservation for integer conversions.
- The implementation emits user-facing diagnostics such as "cannot convert to a pointer type" and aggregate/pointer/vector misuse errors, which are good compile-test anchors.
- Build sensitivity is high because this file pulls on many global headers and hooks; breakage here is likely to surface across multiple front ends, not just one language.
