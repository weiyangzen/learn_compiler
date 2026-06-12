# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-minmax-1.c

## Purpose
Verifies constant folding and type reasoning for `fmin` and `fmax`, including identical-argument cases, pure-function arguments, integer-return conversion builtins, nonnegativity, and NaN behavior.

## Important APIs/Data Structures
`TEST_EQ`, `TEST_EQ_PURE`, `TEST_INT`, `TEST_NONNEG`, and `TEST_NAN` are the core macros. `DECLARE` and `DECLARE2` provide prototypes, and `foo` is the driver function taking scalar values plus integer arguments.

## Control Flow
`main` calls `foo(1,1,1,1,1,1,1,1)`. Inside `foo`, the macro suite checks that `fmin/fmax(x,x)` collapses to `x`, that repeated pure expressions can be reasoned about, that integer-conversion builtins fold like casts on `fmin/fmax` outputs, that absolute-valued inputs keep outputs nonnegative, and that quiet/signaling NaNs are ignored in favor of numeric arguments.

## Dependencies
The file depends on `-fno-math-errno`, builtins for NaN constructors and integer rounding/conversion, and the unresolved `link_error` oracle.

## Integration Points
This is a targeted regression for min/max builtin semantics and the optimizer’s ability to reason about their return ranges and NaN rules.

## Risks
The NaN checks depend on the language rules GCC implements for `fmin`/`fmax`, which differ from plain comparison operators. The pure-function cases also rely on optimization being able to eliminate duplicate evaluations.

## Test/Build Signals
`dg-do link` with an `-O0` skip indicates a folding-oriented regression. Success means every `link_error` path is optimized away.
