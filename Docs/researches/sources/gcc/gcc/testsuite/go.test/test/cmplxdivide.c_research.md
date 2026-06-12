# Research: sources/gcc/gcc/testsuite/go.test/test/cmplxdivide.c

## Purpose
This C program generates Go source containing reference results for complex division edge cases. The Go testsuite uses the generated data as a C99-derived oracle for validating Go complex-number semantics.

## Important APIs/Data Structures
- Array `f[]` holding representative floating-point values: signed zero, finite values, `NAN`, and infinities.
- Helper `fmt(double g)` converts C values to string tokens suitable for Go source, rewriting `0`/`-0` to named Go variables.
- `main` emits a complete Go source file containing `nan`, `inf`, `zero`, and a `tests` slice of complex inputs and expected outputs.
- Uses C99 complex APIs: `double complex`, `creal`, `cimag`, and division operator on complex values.

## Control Flow
- `main` prints a Go file preamble.
- Four nested loops enumerate every numerator/denominator pair from the sample value set for real and imaginary parts.
- For each combination it computes `q = n / d` in C99 and serializes the inputs and result into Go composite literals.
- `fmt` cycles through a small static ring buffer to avoid repeated allocations.

## Dependencies
- Headers `<complex.h>`, `<math.h>`, `<stdio.h>`, and `<string.h>`.
- Requires a C99 compiler to regenerate the checked-in Go file.
- Integrated with Go driver files `cmplxdivide.go` and generated `cmplxdivide1.go` mentioned in the file comments.

## Integration Points
- Serves as a data generator rather than a runtime test itself.
- The emitted Go file is compiled into the Go testsuite to compare Go behavior against C99 results.
- The header comments encode the regeneration workflow used by maintainers.

## Risks
- C99 complex division behavior is the oracle, so platform/compiler differences in libm or complex semantics could affect regenerated output.
- The small string buffer ring in `fmt` is safe only because each call is consumed immediately by `printf` formatting.
- Division by zero, NaN, and infinities are exactly the unstable edge cases being tested.

## Test/Build Signals
- Success means the generator can be compiled with `-std=c99` and emits deterministic Go source.
- In normal testsuite operation, the checked-in generated file is the relevant artifact, not this program’s direct execution.
