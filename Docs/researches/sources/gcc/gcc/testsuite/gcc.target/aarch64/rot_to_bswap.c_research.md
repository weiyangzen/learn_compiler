# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/rot_to_bswap.c

## Purpose
- AArch64 target-specific test coverage for `rot_to_bswap.c`. It centers on top-level functions `foo16`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo16`
- Macro-level contract: `#define N 1024`

## Control Flow
- Function flow is mostly straight-line with 1 explicit loop; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Compiler target controls: `#pragma GCC target "+nosve"`
- Harness-supplied build flags: `{ dg-options "-O2 --param aarch64-autovec-preference=asimd-only" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 --param aarch64-autovec-preference=asimd-only" }`; `{ dg-final { scan-assembler {\trev16\tv([123])?[0-9]\.16b, v([123])?[0-9]\.16b} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler {\trev16\tv([123])?[0-9]\.16b, v([123])?[0-9]\.16b} } }`
