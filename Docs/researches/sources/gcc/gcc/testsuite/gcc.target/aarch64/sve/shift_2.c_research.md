# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/shift_2.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 81 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `TEST_SHIFT_IMM`, `TEST_SHIFT`, `TEST_TYPE`.
- Core scalar/vector types mentioned: `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`.

## Control Flow
- Behavior is emitted primarily through macro templates such as TEST_SHIFT_IMM, TEST_SHIFT, TEST_TYPE, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 2 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include AMT, _reg, __attribute__, vector_size.

## Dependencies
- Uses standard C library headers for fixed-width types or runtime support needed by the test harness.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.
- Macro-generated coverage compresses many cases into one file, but it can make failures harder to localize to a single type or operation variant.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O -msve-vector-bits=2048 -save-temps`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tlsl\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 6 } } */`; `/* { dg-final { scan-assembler-times {\tlsl\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h\n} 4 } } */`; `/* { dg-final { scan-assembler-times {\tlsl\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tlsr\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 3 } } */` ...
