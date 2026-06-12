# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-convert-2.c

## Purpose
Verifies that floating-point builtins such as `ceil`, `floor`, `round`, `nearbyint`, and `rint` are converted into the corresponding integer-returning rounding builtins when the result is immediately cast to `long` or `long long`.

## Important APIs/Data Structures
`TEST_FP2FIXED` is the main macro. It compares casts of builtin floating-return functions against direct integer-return builtin forms like `lceil`, `lfloor`, `lround`, and `lrint`, across all three floating precisions and some narrowing cases.

## Control Flow
`foo(double d, float f, long double ld)` expands `TEST_FP2FIXED` for each builtin family when optimization is enabled and C99 runtime support is available. `main` calls `foo(1.0, 2.0, 3.0)` so the generated code is referenced, but the real oracle is still whether `link_error_*` references disappear.

## Dependencies
The file depends on `../builtins-config.h`, `-ffast-math`, `HAVE_C99_RUNTIME`, unresolved `link_error_*` functions, and type-width comparisons among the FP formats.

## Integration Points
This test targets GCC’s conversion of FP-return builtins into fixed-point-return builtins during optimization. It sits close to builtin simplification and type conversion logic rather than backend math expansion.

## Risks
The optimization is only valid under specific runtime and type-width conditions, so the macro guards are part of the semantic contract. Failures can come from either wrong rewrite decisions or missing availability information for the replacement builtins.

## Test/Build Signals
`dg-do link` means the link succeeds only if the compiler proves every compared form equivalent and eliminates the unresolved failure calls. `-ffast-math` broadens the space of legal transformations.
