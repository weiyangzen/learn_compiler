# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-11.c

## Purpose
This file studies repeated-half constants under baseline `rv64gc`. Every literal has the upper and lower 32-bit halves identical, such as `0xf857f2de_f857f2de`. The test checks whether GCC can exploit that symmetry compactly, likely through build-one-half then duplicate/combine behavior.

## Important APIs/Data Structures
There are 10 `foo_<hex>()` functions. The important harness regex is `add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori`, expected `60` times total. The presence of `pack` even on `rv64gc` indicates the backend or assembler naming here may still accept a synthesis path that forms repeated halves through packing-compatible logic, or at minimum the test is prepared for that instruction family.

## Control Flow
The C layer has no real control flow. The backend likely synthesizes one 32-bit pattern, shifts or duplicates it into both halves, and finalizes the result. The test abstracts over the exact recipe and only checks the aggregate cost across all ten cases.

## Dependencies
The test depends on RV64, the baseline `-march=rv64gc`, DejaGnu compile scanning, and the RISC-V constant synthesis implementation. It also depends on the shared optimization filters used across this test family.

## Integration Points
This file integrates with code that recognizes self-replicating 64-bit constants. It is a useful companion to the feature-gated tests because it reveals what the backend can do without explicit Zba/Zbkb extras.

## Risks
The `pack` token in the scan regex may not actually appear on all toolchains for plain `rv64gc`, so the test relies on aggregate count rather than per-instruction expectations. Because all values have mirrored halves, the coverage is specialized and will not expose issues with asymmetric constants.

## Test/Build Signals
Compile-only DejaGnu test, gated to RV64 and non-`riscv_abi_e`, built with `-march=rv64gc`. Passing requires exactly `60` matches from the allowed instruction family.
