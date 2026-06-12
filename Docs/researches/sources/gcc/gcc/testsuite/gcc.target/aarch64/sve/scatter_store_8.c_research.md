# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/scatter_store_8.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 46 source line(s). It primarily targets memory access lowering for masked/gather/scatter SVE operations.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `INDEX16`, `INDEX32`, `TEST_LOOP`, `TEST_ALL`.
- Core scalar/vector types mentioned: `int16_t`, `int32_t`, `int`, `int8_t`, `uint8_t`, `uint16_t`, `_Float16`, `uint32_t`, `float`, `int64_t`, `uint64_t`, `double`.

## Control Flow
- Behavior is emitted primarily through macro templates such as INDEX16, INDEX32, TEST_LOOP, TEST_ALL, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 `for` loop(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, DATA_TYPE, T.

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
- Primary options: `-O2 -ftree-vectorize -fwrapv --save-temps`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tst1b\tz[0-9]+\.s, p[0-7], \[x[0-9]+, z[0-9]+.s, sxtw\]\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tst1h\tz[0-9]+\.s, p[0-7], \[x[0-9]+, z[0-9]+.s, sxtw 1\]\n} 3 } } */`; `/* { dg-final { scan-assembler-times {\tst1w\tz[0-9]+\.s, p[0-7], \[x[0-9]+, z[0-9]+.s, sxtw 2\]\n} 3 } } */`; `/* { dg-final { scan-assembler-times {\tst1d\tz[0-9]+\.d, p[0-7], \[x[0-9]+, z[0-9]+.d, sxtw 3\]\n} 3 } } */` ...
