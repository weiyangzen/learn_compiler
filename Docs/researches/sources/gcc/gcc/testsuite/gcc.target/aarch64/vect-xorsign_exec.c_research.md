# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-xorsign_exec.c

## Purpose
- xor-sign vector operation runtime coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Key intrinsics/builtins referenced directly: __builtin_copysignf, __builtin_copysign.
- Assembler patterns/oracles: \[ \t\]?eor\[ \t\]?; \[ \t\]?and\[ \t\]?; copysign; \[ \t\]?orr\[ \t\]?; \[ \t\]?fmul\[ \t\]?.
- Local macros shape the test surface: N.

## Control Flow
- The source contains 4 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 2 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps".

## Integration Points
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps".
- Assembler/body expectations: `\[ \t\]?eor\[ \t\]?`; `\[ \t\]?and\[ \t\]?`; `copysign`; `\[ \t\]?orr\[ \t\]?`; `\[ \t\]?fmul\[ \t\]?`.
- Negative codegen checks: `copysign` must not appear; `\[ \t\]?orr\[ \t\]?` must not appear; `\[ \t\]?fmul\[ \t\]?` must not appear.
- Vectorizer dump signals: `vectorized 2 loops` x1.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
