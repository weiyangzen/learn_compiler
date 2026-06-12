# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/extract_last-11.c

## Purpose
This compile-only regression case exercises GCC’s ability to recognize a last-match reduction idiom and lower it through the RVV vectorizer. The logic typically scans a fixed number of elements, updates a `last` variable when a condition holds, and returns that final position.

## Important APIs/data structures
Functions under test: __attribute__. Macro surface: N, TYPE. File-scope state includes last.

## Control flow
The visible control flow is a counted loop with one conditional update to the accumulator that records the last satisfying index or element. The test does not execute; instead, it relies on optimized tree dumps to show a specific extraction/folding artifact. Visible structure counts: 2 loop construct(s), 1 conditional construct(s), 0 `goto` use(s). Attributes appear 1 time(s), usually to freeze inlining/cloning and keep the source shape stable for vectorization.

## Dependencies
The source is largely self-contained and relies mainly on the GCC C front end plus the DejaGnu testsuite harness. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
The key integration point is the `scan-tree-dump` directive looking for `.LEN_FOLD_EXTRACT_LAST` or related vectorizer markers after compilation with RVV-enabled options.

## Risks
The idiom is narrow: small source changes can prevent recognition, and backend changes in reduction finalization can silently return the wrong last element even when vectorization still occurs.

## Test/build signals
3 inline dg directive(s) drive harness mode, target gating, and pattern checks. The file contains explicit dump/assembler expectations for vectorization artifacts or RVV mnemonics. Visible size signals: 24 source lines, 2 loop construct(s), 1 conditional construct(s), 1 attribute marker(s).
