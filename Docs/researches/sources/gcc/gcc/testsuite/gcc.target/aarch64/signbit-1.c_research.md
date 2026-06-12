# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/signbit-1.c

## Purpose
- AArch64 target-specific test coverage for `signbit-1.c`. It centers on top-level functions `fun1`, `fun2`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `fun1`, `fun2`

## Control Flow
- Function flow is mostly straight-line with 2 explicit loops; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `stdint.h`
- Compiler target controls: `#pragma GCC target "+nosve"`
- Harness-supplied build flags: `{ dg-options "-O3 --save-temps" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.

## Test/Build Signals
- DejaGnu directives: `{ dg-do assemble }`; `{ dg-options "-O3 --save-temps" }`; `{ dg-final { scan-assembler-times {\tcmgt\t} 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {\tcmgt\t} 1 } }`
