# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-2.c

## Purpose
This test validates GCC’s composite-type rules when fixed-size arrays, variable length arrays, incomplete arrays, and typedef-wrapped variants meet in conditional expressions. Its stated expectation is that the composite type of a VLA and a fixed-size array should collapse to the fixed-size type, covering bug 22192.

## Important APIs/data structures
- DejaGnu directives:
  - `dg-do compile`
  - `dg-options "-std=iso9899:1999 -pedantic-errors"`
- Assertion-style macros:
  - `TEST_FIXED_SIZE(a)` uses `static int x[sizeof(*(a))];` to require a compile-time known array size.
  - `TEST_VLA(a)` uses `sizeof(*(a))` and conditional expressions against `(__typeof__(**(a)) (*)[1])0` / `[2]` to force compatibility with VLA pointer-to-array forms.
  - `TEST_INCOMPLETE(a)` declares `__typeof__(*(a)) x = { 0 };` and conditional expressions to verify incomplete array pointer behavior.
  - `TEST_COMP_FIX`, `TEST_COMP_VLA`, `TEST_COMP_INC` wrap the above around `i ? a : b`.
- Core pointer types in `foo(int i, int j)`:
  - `int (*pf)[2];`, `int (*pv)[i];`, `int (*pi)[];`
  - Typedef-based aliases `I`, `Ti`, `Tj` and second-order pointer-to-array forms `qf`, `qv`, `qi`, `rf`, `rv`, `ri`.

## Control flow
The function `foo` is a compile-time type exercise, not a runtime algorithm:
1. It declares representative pointer-to-array values for fixed, VLA, and incomplete cases.
2. It feeds every relevant pair into conditional-expression macros such as `i ? a : b`.
3. Each macro encodes the expected composite type by forcing the result to behave as fixed-size, VLA, or incomplete.
4. If GCC computes the wrong composite type, one of the `sizeof`, initializer, or conditional-expression compatibility checks becomes ill-formed and compilation fails.

The first half tests direct `int` and typedef `I` variants. The second half repeats the matrix using nested typedefs `Ti` and `Tj`, where array bounds depend on different parameters (`i` and `j`), increasing pressure on type canonicalization logic.

## Dependencies
- GCC’s C99 composite-type computation for arrays and pointers to arrays.
- GNU `__typeof__`, which the test uses as a compact type introspection tool inside the GCC testsuite.
- DejaGnu compile harness under strict C99 mode.

## Integration points
- Exercises the C front end’s conditional-expression typing rules.
- Touches typedef expansion, VLA bound tracking, incomplete-array compatibility, and canonical type comparison.
- Bridges standard C99 semantics with GCC extension support (`__typeof__`) in testsuite infrastructure.

## Risks
- The macros are dense and rely on indirect compile-time failures, so diagnosing a failure requires understanding macro expansion rather than reading a direct `dg-error`.
- Coverage is semantic rather than behavioral: it proves type compatibility decisions but not code generation for actual array accesses.
- The use of GNU `__typeof__` means the test is GCC-specific even though the underlying rule is from C99.
- Because the result is inferred from conditional-expression type checking, a front-end bug in a different but related rule could fail the test with a misleading symptom.

## Test/build signals
- Pass signal: every macro invocation in `foo` type-checks under pedantic C99 mode.
- Failure signal: any wrong composite type causes compile-time rejection in one of the macro assertions.
- Signal density is high despite the file’s size: nine macro definitions/usages cover a broad cross-product of fixed-size, VLA, incomplete, typedef, and nested typedef cases.
