# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-builtin.c

## Purpose
This file is a compile-only coverage test for the LASX builtin surface in GCC's LoongArch backend. It defines hundreds of thin wrapper functions so the testsuite can confirm that each `__builtin_lasx_*` entry point lowers to the expected assembler mnemonic exactly once.

## Important APIs/Data Structures
- Vector typedefs such as `v32i8`, `v16i16`, `v8i32`, `v4i64`, `v8f32`, and `v4f64` model 256-bit LASX lanes with explicit alignment variants.
- Wrapper functions named `__lasx_*` form the main test API; there are 736 wrappers and 736 matching `scan-assembler-times` directives.
- The wrappers call GCC builtin interfaces like `__builtin_lasx_xvsll_b`, `__builtin_lasx_xvfcmp_slt_d`, `__builtin_lasx_xvpickve_d_f`, and `__builtin_lasx_xvrepli_w`.

## Control Flow
The file has no runtime flow. Its structure is declarative:
1. `dg-options` enables `-mlasx`.
2. `dg-final` directives describe the expected mnemonic-to-wrapper mapping.
3. Typedefs define all operand and result vector shapes.
4. Each wrapper returns a single builtin call, sometimes with a fixed immediate like `1`.

## Dependencies
- GCC testsuite harness directives (`dg-do compile`, `scan-assembler-times`).
- GCC's LoongArch LASX builtin implementation and name mangling.
- Vector type support in the frontend; the file does not include external helper headers.

## Integration Points
- Exercises builtin registration, semantic checking, and backend pattern selection for a wide slice of LASX instructions.
- Uses wrapper names inside assembler regexes, so function naming and emitted symbol labels are part of the contract.
- Covers both data-processing and floating-compare builtins, making it a broad smoke test for the LASX builtin table.

## Risks
- The file checks mnemonic presence, not semantic correctness, so a builtin could still be miscompiled if it emits the right instruction with wrong operands.
- Fixed immediates mostly use `1`, so boundary encodings are not covered here.
- Because the test is compile-only and very large, failures may be noisy and can point to many backend regressions at once.

## Test/Build Signals
- `dg-do compile` keeps the test off hardware and runtime paths.
- `-mlasx` is the only required option; failures usually indicate builtin enablement or lowering issues rather than optimizer behavior.
- The strongest signal is one-for-one assembler matching: every wrapper must emit its expected mnemonic exactly once.
