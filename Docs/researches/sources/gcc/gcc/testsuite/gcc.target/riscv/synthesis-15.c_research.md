# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-15.c

## Purpose
This file exercises ten unrelated-looking asymmetric constants under baseline `rv64gc`. Compared with the more regular pattern sets, these literals are closer to "real world awkward values" and help verify that GCC still finds compact synthesis strategies when symmetry is weak.

## Important APIs/Data Structures
The test consists of ten `foo_<hex>()` leaf functions and one aggregate regex over `add|addi|bseti|li|pack|ret|sh1add|sh2add|sh3add|slli|srli|xori|or`, expecting `60`. The constants mix dense and sparse halves, sign-heavy prefixes, and irregular byte patterns. One notable source-level detail is that the function name `foo_0x6699f19c19660e63` does not match its returned literal `0xe699f19c19660e63UL`, which is either a typo in the name or an intentional non-semantic label mismatch.

## Control Flow
C control flow is trivial. Backend flow is more complex than in the regular families because there is less obvious repeated structure to exploit; GCC likely relies on a combination of `li`, shifts, merges, and small fix-ups. The file keeps the assertion at the aggregate level to allow that mix to vary per constant.

## Dependencies
The file depends on RV64GC support, GCC's RISC-V constant expansion and combine passes, and DejaGnu's compile/scan harness. It also inherits the shared skip list for optimization modes.

## Integration Points
This case integrates with the fallback and mixed-strategy parts of constant synthesis rather than one narrow peephole. It is useful as a regression net when backend work focuses too much on clean synthetic patterns and accidentally hurts irregular constants.

## Risks
The function-name/value mismatch is a maintenance risk because anyone using the name as documentation will be misled. The aggregate count also hides per-constant regressions. Since the constants are heterogeneous, failures may be harder to diagnose than in the more systematic files.

## Test/Build Signals
Compile-only DejaGnu test, gated to RV64 and non-`riscv_abi_e`, compiled with `-march=rv64gc`. The expected assembler total is `60` across the allowed instruction family.
