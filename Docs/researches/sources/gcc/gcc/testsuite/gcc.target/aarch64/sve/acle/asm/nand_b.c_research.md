# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/nand_b.c

## Purpose
This file is a focused predicate-logic test for SVE `nand`. It verifies that the boolean ACLE intrinsic lowers to the predicate `nand` instruction with the expected operand ordering.

## Important APIs/Data Structures
The only tested APIs are `svnand_b_z` and overloaded `svnand_z`. The harness macro is `TEST_UNIFORM_P`. Important data structures are predicate registers `p0`, `p1`, `p2`, and `p3`.

## Control Flow
The file contains exactly three cases: destination tied to the first input, destination tied to the second input, and a fully untied form. Each case checks the emitted predicate `nand` instruction directly, without extra data movement or vector setup.

## Dependencies
`test_sve_acle.h` supplies the predicate test macros and intrinsic declarations. Final validation is performed by the file’s `check-function-bodies` DejaGnu footer.

## Integration Points
This test connects ACLE predicate intrinsics to the AArch64 SVE predicate instruction set rather than vector arithmetic. It also confirms that the overloaded alias behaves identically to the explicitly typed boolean form.

## Risks
Predicate instructions often have different operand constraints from vector operations, so treating them like ordinary vector logic could cause regressions. Because the file is minimal, any backend change to operand ordering or predicate merge semantics will surface immediately.

## Test/Build Signals
The primary signal is successful `check-function-bodies` matching for 3 functions. The expected instruction is `nand` on predicate registers.
