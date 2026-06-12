# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-2.c

## Purpose
This file is a focused RV64 synthesis regression for constants that should all lower to the same three-instruction shape. It defines 367 constant-returning leaf functions and explicitly documents the intended form as `lui + slli.uw + addi`, making it a pattern-specific check rather than a broad count-only sweep.

## Important APIs/Data Structures
The file-level API is again the repeated `foo_<hex>()` leaf-function family. The substantive structure is the collection of carefully chosen constants whose bit layout should force zero-extending left shift materialization. The harness uses three separate `scan-assembler-times` directives to count `add`, `slli.uw`, and `addi` exactly `367` times each under `-march=rv64gcb`.

## Control Flow
Each function directly returns a literal and contains no branches. The meaningful flow is in the backend pipeline: parse the constant, select the `lui` seed, apply `slli.uw` to position the upper 32-bit payload without sign contamination, and finish with `addi`. The test validates that all functions share that same synthesis recipe by checking per-instruction totals rather than function-by-function disassembly.

## Dependencies
Dependencies are GCC's RISC-V code generator, DejaGnu compile scanning, RV64 availability, and ISA support for `slli.uw` from the enabled extension set in `rv64gcb`. As with sibling files, the test depends on the `-O1`-style compilation profile enforced through aggressive skip directives.

## Integration Points
This test sits directly on the constant-materialization logic that decides when `slli.uw` is profitable or required. It will move if the backend changes legalization around 32-bit chunks, if instruction combiner logic rewrites the sequence, or if `li` expansion learns an alternative encoding for the same family of values.

## Risks
The file assumes exact sequence uniformity. If the backend gains a shorter or equally valid alternative for some subset of constants, the test will fail even if code quality improves. The file comment itself is slightly malformed because the explanatory `/* All these cases...` comment is not closed on that line, but GCC testsuite sources often tolerate this because the next comment opener continues the block.

## Test/Build Signals
Build mode is compile-only for non-`riscv_abi_e` RV64 targets. ISA selection is `-march=rv64gcb`. The test expects `367` matches each for `add`, `slli.uw`, and `addi`, which encodes the intended three-operation materialization count across the entire file.
