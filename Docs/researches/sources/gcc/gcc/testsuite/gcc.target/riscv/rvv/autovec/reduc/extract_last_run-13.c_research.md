# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/extract_last_run-13.c

## Purpose
This runtime case validates the `extract_last` reduction pattern, where a loop tracks the last index or value satisfying a condition and GCC is expected to vectorize the search correctly on RVV.

## Important APIs/data structures
Functions under test: __attribute__. File-scope state includes a, ret.

## Control flow
The file either defines or includes the search kernel, prepares fixed-size input arrays, executes the kernel under test, and aborts if the returned last-match position differs from the scalar expectation. The runtime contract focuses on correctness of the final extracted element rather than instruction counts. Visible structure counts: 1 loop construct(s), 1 conditional construct(s), 0 `goto` use(s). Attributes appear 1 time(s), usually to freeze inlining/cloning and keep the source shape stable for vectorization.

## Dependencies
Includes: extract_last-13.c. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
It belongs to the `reduc/` family and pairs naturally with a compile-only `extract_last-*` source that checks optimizer recognition via dump scanning. Together they bind vectorizer pattern matching to observable semantics.

## Risks
Off-by-one handling, initial sentinel values, and masked-lane finalization are the likely failure points. These are precisely the areas where a vectorizer can preserve most work while still returning the wrong last match.

## Test/build signals
2 inline dg directive(s) drive harness mode, target gating, and pattern checks. Runtime self-checks use `__builtin_abort` in 1 location(s). Visible size signals: 22 source lines, 1 loop construct(s), 1 conditional construct(s), 1 attribute marker(s).
