# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-5.c

## Purpose
This test checks that `-Waddress` handles addresses of inline functions, weak functions, scalar objects, and arrays correctly, warning only when the symbol's address is guaranteed non-null.

## Important APIs/data structures
- It defines a matrix of function declarations: external inline, static inline, plain inline, weak, and weakref.
- It defines analogous object cases for scalars and arrays, including ordinary, weak, and weakref symbols.
- Test functions `test_function_eqz`, `test_function_if`, `test_scalar`, and `test_array` contain the annotated comparisons and truthiness checks.
- `dg-require-weak` ensures the platform supports weak symbols, and `dg-prune-output` filters expected auxiliary diagnostics.

## Control flow
The test assigns comparison results into `*p++` or uses functions in `if` conditions to trigger `-Waddress` analysis. Non-weak definitions and declarations with guaranteed addresses should warn; weak declarations and weakrefs may legitimately compare equal to null and therefore should not.

## Dependencies
The file depends on GCC's handling of weak symbols, inline semantics, and address diagnostics. No library headers are needed.

## Integration points
This test links warning behavior to symbol linkage semantics, not just expression shape. It ensures `-Waddress` respects ELF-like weak reference rules and does not over-warn on symbols that may resolve to zero.

## Risks
Weak symbol semantics vary by target and object format, so the test is conditioned on weak support. Changes to inline emission rules or symbol resolution assumptions can easily affect which addresses are considered definitely non-null.

## Test/build signals
Compilation succeeds only if warnings appear for the guaranteed-non-null cases and remain absent for weak and weakref cases. The prune directives prevent unrelated linker-style diagnostics from obscuring the result.
