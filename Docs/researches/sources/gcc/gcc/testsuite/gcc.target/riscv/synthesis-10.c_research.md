# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-10.c

## Purpose
This is a very small feature-enabled regression that checks whether richer bitmanip support produces compact synthesis for two difficult RV64 constants. Unlike the broader `rv64gcb` files, it uses an explicit feature mix `rv64gc_zba_zbb_zbkb_zbs`, suggesting the goal is to validate newer instruction opportunities such as `pack` in combination with shift/add logic.

## Important APIs/Data Structures
The source contains only two `foo_<hex>()` functions. The key harness structure is the instruction regex `add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori`, with total count `10`. Inclusion of `pack`, `srli`, and `xori` signals that the intended synthesis may assemble halves or transform subwords instead of relying on a plain `li` expansion.

## Control Flow
Each function is a single return statement. The backend flow is where the test matters: decompose each constant, use the extra Zb* features to combine pieces efficiently, then ensure the final assembler stays within the expected five-instruction average per function.

## Dependencies
Dependencies are GCC's RISC-V backend, DejaGnu compile scanning, RV64 target support, and explicit `zba`, `zbb`, `zbkb`, and `zbs` ISA extensions. The optimization skip list again forces the stable `-O1`-style environment.

## Integration Points
This file sits at the intersection of constant synthesis and extension-aware instruction selection. It should change when GCC learns better `pack`-based materialization or when the Zb* feature predicates in the backend are adjusted.

## Risks
With only two functions, the coverage is narrow. The test is also highly extension-specific, so it may not detect regressions that only occur in the baseline `rv64gc` path. Conversely, it can fail on intentional improvement if the backend finds a shorter sequence outside the regex.

## Test/Build Signals
Compile-only, requires RV64 and excludes `riscv_abi_e`. Built with `-march=rv64gc_zba_zbb_zbkb_zbs`. The success criterion is exactly `10` matches across the allowed synthesis instructions.
