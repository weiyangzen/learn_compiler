# Research: sources/gcc/gcc/algol68/a68-low-ints.cc

## Purpose
`a68-low-ints.cc` lowers Algol 68 integer-family operations. It covers skip values, min/max queries, sign and absolute value, widening/shortening across integer sizes, arithmetic/comparison operators, modulus with Algol semantics, and integer exponentiation.

## Important APIs and data structures
- `a68_get_int_skip_tree`: selects the correct zero constant for `SHORT SHORT INT` through `LONG LONG INT`.
- Range helpers: `a68_int_maxval`, `a68_int_minval`.
- Unary helpers: `a68_int_sign`, `a68_int_abs`, `a68_int_leng`, `a68_int_shorten`.
- Binary arithmetic/comparison helpers: `a68_int_plus`, `a68_int_minus`, `a68_int_mult`, `a68_int_div`, `a68_int_eq`, `a68_int_ne`, `a68_int_lt`, `a68_int_le`, `a68_int_gt`, `a68_int_ge`.
- Derived operations: `a68_int_mod`, `a68_int_pow`.

## Control flow
- Most operations are single `fold_build*` expressions with caller-supplied source locations.
- `a68_int_shorten` saves the input and clamps it to destination min/max representable values before converting, rather than relying on truncation wraparound.
- `a68_int_mod` explicitly implements Revised Report semantics: compute `r = a - (a / b) * b` and, if `r < 0`, add `ABS b`.
- `a68_int_pow` lowers exponentiation into an explicit loop in a temporary range: initialize `index` and accumulator `p`, iterate until `index == b`, multiply `p *= a`, increment index, and return zero when the exponent is negative.

## Dependencies
- GCC tree/folding APIs.
- `a68.h` for mode-to-type mapping, temporary variables, range helpers, and skip values.

## Integration points
- Consumed broadly by operator lowering, loops, bounds computations, and any parsed arithmetic over integer modes.
- Integer max/min helpers are reused by loop lowering in `a68-low-clauses.cc`.

## Risks
- `a68_int_pow` is linear in the exponent and emits explicit loop trees rather than using builtin exponentiation or exponentiation by squaring.
- Negative exponents return zero by construction, matching the comment/spec excerpt here but worth verifying against the intended Algol dialect behavior.
- `a68_int_div` uses `TRUNC_DIV_EXPR`; correctness of higher-level operators depends on surrounding code accounting for Algol-specific remainder semantics via `a68_int_mod`.

## Test/build signals
- Unsupported modes fall into `gcc_unreachable`.
- The clamp logic in `a68_int_shorten` and loop generation in `a68_int_pow` are obvious spots where generated GENERIC should be inspected if arithmetic regressions appear.
- No embedded runtime checks exist here; correctness is primarily a tree-generation/build signal.
