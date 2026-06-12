# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/saddw-2.c

## Purpose
- AArch64 target-specific test coverage for `saddw-2.c`. It centers on top-level functions `t6`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `t6`

## Control Flow
- Function flow is mostly straight-line with 1 explicit loop; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Compiler target controls: `#pragma GCC target "+nosve"`
- Harness-supplied build flags: `{ dg-options "-O3" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O3" }`; `{ dg-final { scan-assembler "saddw" } }`; `{ dg-final { scan-assembler "saddw2" } }`
- Post-build validation relies on: `{ dg-final { scan-assembler "saddw" } }`; `{ dg-final { scan-assembler "saddw2" } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
