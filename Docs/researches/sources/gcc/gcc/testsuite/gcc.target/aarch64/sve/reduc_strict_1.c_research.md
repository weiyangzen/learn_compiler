# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/reduc_strict_1.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 28 source line(s). It primarily targets reduction recognition and SVE horizontal lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Macro layer: `NUM_ELEMS`, `DEF_REDUC_PLUS`, `TEST_ALL`.
- Core scalar/vector types mentioned: `int`, `_Float16`, `float`, `double`.

## Control Flow
- Behavior is emitted primarily through macro templates such as NUM_ELEMS, DEF_REDUC_PLUS, TEST_ALL, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 `for` loop(s), 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, TYPE, T.

## Dependencies
- Relies on GCC vectorizer passes being enabled, so the expected behavior is coupled to tree-vect analysis and AArch64 cost modelling.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Also serves as a vectorizer integration point, because scalar source patterns are expected to become scalable SVE loops or reductions.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.
- Macro-generated coverage compresses many cases into one file, but it can make failures harder to localize to a single type or operation variant.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2 -ftree-vectorize`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tfadda\th[0-9]+, p[0-7], h[0-9]+, z[0-9]+\.h} 2 } } */`; `/* { dg-final { scan-assembler-times {\tfadda\ts[0-9]+, p[0-7], s[0-9]+, z[0-9]+\.s} 2 } } */`; `/* { dg-final { scan-assembler-times {\tfadda\td[0-9]+, p[0-7], d[0-9]+, z[0-9]+\.d} 2 } } */`.
