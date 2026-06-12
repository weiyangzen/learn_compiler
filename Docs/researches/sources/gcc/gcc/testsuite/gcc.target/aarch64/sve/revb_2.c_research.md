# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/revb_2.c

## Purpose
- This file is a GCC `assemble-only code-generation test` under `gcc.target/aarch64/sve`, spanning 10 source line(s). It primarily targets instruction selection for element rearrangement or scalar/vector idioms.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `revb_1.c`.

## Control Flow
- The file is small and direct, with no large helper framework inside the source itself.

## Dependencies
- Pulls in local test fragments or support files: `revb_1.c`.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `assemble`.
- Primary options: `-O -msve-vector-bits=256 --save-temps -mbig-endian`.
- Post-build checks present: `/* { dg-final { scan-assembler-not {\ttbl\t} } } */`; `/* { dg-final { scan-assembler-times {\trevb\tz[0-9]+\.d, p[0-7]/m, z[0-9]+\.d} 1 } } */`; `/* { dg-final { scan-assembler-times {\trevb\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s} 1 } } */`; `/* { dg-final { scan-assembler-times {\trevb\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h} 1 } } */`.
