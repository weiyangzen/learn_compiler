# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vusdot-autovec.c

## Purpose
This file is an autovectorization/codegen test. The file consists of narrow wrappers and testsuite directives around the target operation. It exercises `vusdot-autovec`.

## Important APIs/Data Structures
Key intrinsics/built-ins: `vusdot-autovec`.

## Control Flow
The central control flow is loop-based. The test feeds a simple counted loop or repeated wrappers into the compiler so the backend or vectorizer has a predictable pattern to lower, then validates the resulting assembly.

## Dependencies
Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vusdot-autovec` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O3 -march=armv8.2-a+i8mm" }`; `{ dg-final { scan-assembler-times {\tusdot\t} 2 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times {\tusdot\t} 2 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
