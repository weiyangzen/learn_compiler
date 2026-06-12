# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/revb_1.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 33 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms; builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Macro layer: `MASK_2`, `MASK_4`, `MASK_8`, `MASK_16`, `MASK_32`, `INDEX_32`, `PERMUTE`, `TEST_ALL`.
- Compiler builtins under test: `__builtin_shuffle`.

## Control Flow
- Behavior is emitted primarily through macro templates such as MASK_2, MASK_4, MASK_8, MASK_16, MASK_32, INDEX_32, PERMUTE, TEST_ALL, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, vector_size, REV_NUNITS, NUNITS, T.

## Dependencies
- The main external dependency is the GCC testsuite harness plus the specific AArch64/SVE backend mode implied by this assemble-only code-generation test.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.
- Macro-generated coverage compresses many cases into one file, but it can make failures harder to localize to a single type or operation variant.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O -msve-vector-bits=256 --save-temps -mlittle-endian`.
- Post-build checks present: `/* { dg-final { scan-assembler-not {\ttbl\t} } } */`; `/* { dg-final { scan-assembler-times {\trevb\tz[0-9]+\.d, p[0-7]/m, z[0-9]+\.d} 1 } } */`; `/* { dg-final { scan-assembler-times {\trevb\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s} 1 } } */`; `/* { dg-final { scan-assembler-times {\trevb\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h} 1 } } */`.
