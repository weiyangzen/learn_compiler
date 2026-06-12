# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/reduc/reduc_strict-3.c

## Purpose
This compile-only file targets strict floating-point reduction vectorization. It builds reduction loops where GCC must preserve ordered accumulation or other strict semantics while still choosing the appropriate RVV reduction instruction.

## Important APIs/data structures
Functions under test: slp_reduc_plus. File-scope state includes tmp.

## Control flow
Macro-generated functions walk arrays, update one or more accumulators, and return a post-processed reduction result. The tests rely on assembler scanning instead of execution, so the interesting control flow is the scalar source recurrence that the vectorizer must respect. Visible structure counts: 2 loop construct(s), 0 conditional construct(s), 0 `goto` use(s).

## Dependencies
The source is largely self-contained and relies mainly on the GCC C front end plus the DejaGnu testsuite harness. Reduction cases depend on the vectorizer recognizing idiomatic scalar recurrences and mapping them to RVV reduction or mask operations.

## Integration points
The integration point is the ordered floating reduction machinery in GCC, usually visible through `vfredosum.vs` expectations combined with `-fno-vect-cost-model` and RVV target options.

## Risks
Strict floating-point tests are brittle because equivalent-looking transformations are not always legal. Changes in reassociation, exception behavior, or NaN handling can violate the intent even if the generated code still looks vectorized.

## Test/build signals
3 inline dg directive(s) drive harness mode, target gating, and pattern checks. The file contains explicit dump/assembler expectations for vectorization artifacts or RVV mnemonics. Visible size signals: 18 source lines, 2 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
