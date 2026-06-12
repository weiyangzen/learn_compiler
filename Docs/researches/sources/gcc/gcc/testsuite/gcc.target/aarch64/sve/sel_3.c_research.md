# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/sel_3.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 88 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms; builtin-to-vectorizer lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `stdint.h`.
- Macro layer: `MASK_32`, `MASK_16`, `MASK_8`.
- Named functions: `permute_vnx16qi`, `permute_vnx8hi`, `permute_vnx4si`, `permute_vnx8hf`, `permute_vnx4sf`.
- Core scalar/vector types mentioned: `int8_t`, `int16_t`, `int32_t`, `_Float16`, `float`.
- Compiler builtins under test: `__builtin_shuffle`.

## Control Flow
- Visible entry points: permute_vnx16qi, permute_vnx8hi, permute_vnx4si, permute_vnx8hf, permute_vnx4sf.
- Syntactic control-flow markers in the source: 5 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, vector_size, ptrue, __builtin_shuffle.

## Dependencies
- Uses standard C library headers for fixed-width types or runtime support needed by the test harness.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O2 -msve-vector-bits=256 --save-temps`.
- Post-build checks present: `/* { dg-final { check-function-bodies "**" "" } } */`.
