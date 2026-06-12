# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-6.c

## Purpose
This file shifts from sparse positive constants to mostly all-ones negative-looking masks with selected cleared bits, for example values ending in `...f7ff`. Its purpose is to verify that RV64 constant synthesis can efficiently exploit clear-bit operations when materializing complements and near-all-ones masks.

## Important APIs/Data Structures
The file contains 38 `foo_<hex>()` literal-return functions. The crucial harness detail is that the accepted instruction regex adds `bclri` alongside `bseti`, `add`, `addi`, `li`, `sh*add`, and `slli`. That makes the test explicitly about bit clear support under `rv64gcb`, not just generic constant loading.

## Control Flow
There is no branching in the C bodies. The meaningful flow is backend selection: start from a dense all-ones base or related seed value, clear selected bits with `bclri`, then use any remaining shifts or adds needed to finish the literal. The test validates the overall compactness of those choices with a single expected total of `156`.

## Dependencies
The file depends on RV64 support, the `rv64gcb` ISA configuration, GCC's bitmanip-aware immediate synthesis, and DejaGnu's compile-and-scan machinery. As with sibling files, the optimization-level skip list is part of the reproducibility strategy.

## Integration Points
This test hooks directly into the RISC-V backend logic that recognizes complements and near-complements as profitable `bclri` candidates. It can move if the backend changes how it canonicalizes negative constants before expansion or if bitmanip instructions are enabled/disabled differently by `-march`.

## Risks
A coarse count of `156` does not prove every function actually used `bclri`; it only proves the total instruction budget fits the expected family. The file is also sensitive to changes in canonicalization of signed versus unsigned constant forms, since the literals are written as `unsigned long` but many have all-high-bits-set structure.

## Test/Build Signals
Compile-only test, gated to RV64 and non-`riscv_abi_e`, built with `-march=rv64gcb`. The decisive signal is `scan-assembler-times` over `add|addi|bseti|bclri|li|ret|sh1add|sh2add|sh3add|slli` with expected total `156`.
