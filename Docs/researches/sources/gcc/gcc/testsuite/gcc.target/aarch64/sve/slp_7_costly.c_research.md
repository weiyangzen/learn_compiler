# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/slp_7_costly.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 43 source line(s). It primarily targets SLP vectorizer pattern formation.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `VEC_PERM`, `TEST_ALL`.
- Core scalar/vector types mentioned: `int`, `int64_t`, `uint64_t`, `double`.

## Control Flow
- Behavior is emitted primarily through macro templates such as VEC_PERM, TEST_ALL, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 `for` loop(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, TYPE, T.

## Dependencies
- Uses standard C library headers for fixed-width types or runtime support needed by the test harness.
- Relies on GCC vectorizer passes being enabled, so the expected behavior is coupled to tree-vect analysis and AArch64 cost modelling.
- Floating-point expectations are tied to relaxed math flags, which intentionally allow reassociation and reciprocal-style transforms.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Also serves as a vectorizer integration point, because scalar source patterns are expected to become scalable SVE loops or reductions.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.
- Macro-generated coverage compresses many cases into one file, but it can make failures harder to localize to a single type or operation variant.
- Math-optimization flags can mask strict IEEE differences, so a pass may satisfy this test while still behaving differently under stricter floating-point modes.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2 -ftree-vectorize -msve-vector-bits=scalable -ffast-math -fno-vect-cost-model`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tld4d\t} 3 } } */`; `/* { dg-final { scan-assembler-not {\tld1d\t} } } */`; `/* { dg-final { scan-assembler-times {\tuaddv\td[0-9]+, p[0-7], z[0-9]+\.d} 8 } } */`; `/* { dg-final { scan-assembler-times {\tfaddv\td[0-9]+, p[0-7], z[0-9]+\.d} 4 } } */` ...
