# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-13.c

## Purpose
This file mirrors the asymmetric-constant scenario of `synthesis-12.c` but enables `Zba` with `-march=rv64gc_zba`. Its purpose is to verify that address-generation style shift-add instructions can reduce the cost of assembling these nine structured literals.

## Important APIs/Data Structures
The source defines nine `foo_<hex>()` functions returning large 64-bit constants with non-identical upper and lower regions. The regex matches `add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori|or`, and the expected total is `54`. Relative to the plain `rv64gc` case, the enabled `Zba` instructions are the main API difference even though the regex remains broad.

## Control Flow
The functions themselves are trivial. The real flow is target-feature-driven: GCC may recognize opportunities to replace generic shift-plus-add sequences with `sh1add`, `sh2add`, or `sh3add` when `Zba` is available, then merge partial values as needed.

## Dependencies
This test depends on RV64, baseline GC plus `Zba`, DejaGnu compile scanning, and backend instruction selection that is aware of target feature bits. It also depends on the shared optimization-mode restrictions for stable counts.

## Integration Points
It integrates with the part of the RISC-V backend that toggles code-generation strategies based on `Zba`. Comparing this file to `synthesis-12.c` is useful for understanding whether feature-gated shift-add fusion is being applied to asymmetric constant synthesis.

## Risks
The count is still aggregate, so it cannot show which individual constants benefit from `Zba`. The expected total here is higher than in `synthesis-12.c`, which means the relationship is not simply "feature enabled equals fewer instructions"; backend maintainers must read failures carefully rather than assuming monotonic improvement.

## Test/Build Signals
Compile-only DejaGnu test, gated to RV64 and non-`riscv_abi_e`, built with `-march=rv64gc_zba`. Passing requires an aggregate assembler count of `54` over the allowed instruction family including `or` and `sh*add`.
