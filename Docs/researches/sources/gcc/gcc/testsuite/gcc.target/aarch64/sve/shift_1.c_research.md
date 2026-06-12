# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/shift_1.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 108 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `DO_REG_OPS`, `DO_IMMEDIATE_OPS`.
- Core scalar/vector types mentioned: `int`, `int32_t`, `int64_t`, `int8_t`, `int16_t`.

## Control Flow
- Behavior is emitted primarily through macro templates such as DO_REG_OPS, DO_IMMEDIATE_OPS, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 9 `for` loop(s).
- Key helper/intrinsic calls appearing in expressions include TYPE.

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
- DejaGnu mode: `assemble`.
- Primary options: `-O2 -ftree-vectorize --save-temps`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tasrr?\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tlsrr?\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tlslr?\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tasrr?\tz[0-9]+\.d, p[0-7]/m, z[0-9]+\.d, z[0-9]+\.d\n} 2 } } */` ...
