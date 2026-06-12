# Research: sources/gcc/gcc/algol68/a68-low-reals.cc

## Purpose
This file implements lowering helpers for Algol 68 REAL-family values. It covers SKIP construction, mathematical constants and environment values, builtin math entry-point selection, conversions between precision levels, integer extraction, comparisons, arithmetic, and exponentiation.

## Important APIs/Data Structures
`a68_get_real_skip_tree(MOID_T *m)` maps `REAL`, `LONG REAL`, and `LONG LONG REAL` to a typed zero.
Constant/value helpers include `a68_real_pi`, `a68_real_maxval`, `a68_real_minval`, `a68_real_smallval`, `a68_real_sign`, and `a68_real_abs`.
Builtin-selector helpers include `a68_real_sqrt`, `a68_real_tan`, `a68_real_sin`, `a68_real_cos`, `a68_real_acos`, `a68_real_asin`, `a68_real_atan`, `a68_real_ln`, `a68_real_log`, and `a68_real_exp`.
Conversion helpers include `a68_real_leng`, `a68_real_shorten`, `a68_real_entier`, and `a68_real_round`.
Arithmetic/comparison helpers expose `a68_real_plus`, `minus`, `mult`, `div`, `eq`, `ne`, `lt`, `le`, `gt`, `ge`, and `a68_real_pow`.

## Control Flow
Most helpers are branchy selectors over the Algol 68 mode or GCC real type. They choose the appropriate GCC builtin or build a simple GENERIC expression.
Shortening is the most semantic-heavy path: it computes target-mode extrema, compares the source value against them, and saturates before converting.
`ENTIER` and `ROUND` choose type-specific floor/round builtins based on both source real precision and destination integer width.
Exponentiation selects between floating and integer-exponent builtins such as `powf` versus `powif`.

## Dependencies
This file depends on GCC real-value APIs, builtin declarations, standard type nodes, and global Algol 68 type objects from `a68.h`.
It also relies on `math.h` only for comments/documentation context around floating-point operations; the actual lowering uses GCC builtins.

## Integration Points
`a68-low-prelude.cc` is the main consumer, mapping standard operators and environment enquiries onto these helpers.
Any coercion path that widens or shortens reals eventually routes through this file.

## Risks
The file hard-codes mode-to-builtin tables, so adding new real widths or changing the mapping would require touching many selectors.
Shortening intentionally saturates rather than trapping, which is a semantic choice that downstream code must rely on consistently.

## Test/Build Signals
The main compile-time signal is that builtin lookups succeed and mode/type combinations hit expected branches instead of `gcc_unreachable`.
Runtime validation comes from correct values for environment enquiries, numeric conversions, and math-operator lowering in the generated code.

