# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/popcount_1.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 22 source line(s). It primarily targets vectorized popcount lowering; builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Named functions: `__attribute__`.
- Core scalar/vector types mentioned: `int`, `uint32_t`, `uint64_t`.
- Compiler builtins under test: `__builtin_popcount`, `__builtin_popcountll`.

## Control Flow
- Visible entry points: __attribute__.
- Syntactic control-flow markers in the source: 2 `for` loop(s).
- Key helper/intrinsic calls appearing in expressions include popcount_32, __builtin_popcount, popcount_64, __builtin_popcountll.

## Dependencies
- Uses standard C library headers for fixed-width types or runtime support needed by the test harness.
- Relies on GCC vectorizer passes being enabled, so the expected behavior is coupled to tree-vect analysis and AArch64 cost modelling.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Also serves as a vectorizer integration point, because scalar source patterns are expected to become scalable SVE loops or reductions.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O2 -ftree-vectorize --save-temps`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tcnt\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tcnt\tz[0-9]+\.d, p[0-7]/m, z[0-9]+\.d\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tuzp1\tz[0-9]+\.s, z[0-9]+\.s, z[0-9]+\.s\n} 1 } } */`.
