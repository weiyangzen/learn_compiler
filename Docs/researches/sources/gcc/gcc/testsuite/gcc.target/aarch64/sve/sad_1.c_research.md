# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/sad_1.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 28 source line(s). It primarily targets builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `DEF_SAD`.
- Core scalar/vector types mentioned: `int`, `int32_t`, `uint8_t`, `int8_t`, `int64_t`, `uint16_t`, `int16_t`.
- Compiler builtins under test: `__builtin_abs`.

## Control Flow
- Behavior is emitted primarily through macro templates such as DEF_SAD, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 `for` loop(s), 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, TYPE2, __builtin_abs.

## Dependencies
- Uses standard C library headers for fixed-width types or runtime support needed by the test harness.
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
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tuabd\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tsabd\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tudot\tz[0-9]+\.s, z[0-9]+\.b, z[0-9]+\.b\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tuabd\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h\n} 1 } } */` ...
