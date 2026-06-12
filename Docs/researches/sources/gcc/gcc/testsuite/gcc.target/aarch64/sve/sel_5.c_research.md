# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/sel_5.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 50 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms; builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `MASK_32`, `MASK_16`, `MASK_8`, `MASK_4`, `INDEX_32`, `INDEX_16`, `INDEX_8`, `INDEX_4`, `PERMUTE`.
- Core scalar/vector types mentioned: `int8_t`, `int16_t`, `int32_t`, `int64_t`, `_Float16`, `float`, `double`.
- Compiler builtins under test: `__builtin_shuffle`.

## Control Flow
- Behavior is emitted primarily through macro templates such as MASK_32, MASK_16, MASK_8, MASK_4, INDEX_32, INDEX_16, INDEX_8, INDEX_4 ..., so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, vector_size, type, __builtin_shuffle.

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
- Primary options: `-O2 -msve-vector-bits=256 --save-temps`.
- Post-build checks present: `/* { dg-final { scan-assembler-not {\ttbl\t} } } */`; `/* { dg-final { scan-assembler-times {\tsel\tz[0-9]+\.b, p[0-9]+, z[0-9]+\.b, z[0-9]+\.b\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tsel\tz[0-9]+\.h, p[0-9]+, z[0-9]+\.h, z[0-9]+\.h\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tsel\tz[0-9]+\.s, p[0-9]+, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */` ...
