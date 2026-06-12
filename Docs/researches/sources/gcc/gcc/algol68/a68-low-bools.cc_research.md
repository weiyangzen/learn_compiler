# Research: sources/gcc/gcc/algol68/a68-low-bools.cc

## Purpose
`a68-low-bools.cc` is the minimal lowering layer for Algol 68 `BOOL` values. It defines the skip value, absolute-value conversion, and equality/inequality operations as GCC tree expressions.

## Important APIs and data structures
- `a68_get_bool_skip_tree`: returns `FALSE`/zero as the skip value for `BOOL`.
- `a68_bool_abs`: converts a boolean into `INT`, producing zero or nonzero integer form.
- `a68_bool_eq`, `a68_bool_ne`: construct boolean comparisons using GCC `EQ_EXPR` and `NE_EXPR`.
- Uses global type nodes `a68_bool_type`, `a68_int_type`, and `boolean_type_node`.

## Control flow
- All functions are direct expression builders with no local scopes, declarations, or side-effect sequencing.
- Skip and absolute-value helpers use `build_int_cst` and `fold_convert`.
- Comparison helpers use `fold_build2_loc` so caller-provided source locations propagate into diagnostics/debug info.

## Dependencies
- GCC tree construction/folding headers.
- `a68.h` for Algol type globals.

## Integration points
- Used by higher-level operator and coercion lowering whenever parsed `BOOL` operations need GENERIC trees.
- Shares the same scalar-type setup performed in `a68-lang.cc`.

## Risks
- Semantics are intentionally thin; any richer Algol boolean behavior must be enforced by callers before reaching this layer.
- `a68_bool_abs` treats boolean truth as integer convertibility; if Algol-specific truth encoding ever diverges from GCC boolean representation, this file would need adjustment.

## Test/build signals
- The main build signal is successful use of `a68_bool_type`/`a68_int_type` initialized earlier in the front end.
- No runtime checks or explicit tests are embedded here; failures would surface as bad typing in generated GENERIC.
