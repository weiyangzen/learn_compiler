# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/rotate_xar_1.c

## Purpose
- AArch64 target-specific test coverage for `rotate_xar_1.c`; the source comment describes it as g1: movi? [vdz][0-9]+\.?(?:[0-9] [bhsd])?, #?0 xar v0\.2d, v[0-9]+\.2d, v[0-9]+\.2d, #39 ret. It centers on top-level functions `G1`, `G2`, `G3`, `G4`, and others; key operations through `vector_size`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `G1`, `G2`, `G3`, `G4`, `G5`, `G6`, `G7`
- Compiler builtins or ACLE intrinsics under test: `vector_size`
- Attributes or ABI markers: `vector_size (16`, `vector_size (8`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Compiler target controls: `#pragma GCC target "+sve2+sha3"`
- Harness-supplied build flags: `{ dg-options "-O2" }`
- Referenced call targets or helper APIs: `vector_size`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `vector_size (16`, `vector_size (8`.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2" }`; `{ dg-final { check-function-bodies " " "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" } }`
- The source contains 7 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
