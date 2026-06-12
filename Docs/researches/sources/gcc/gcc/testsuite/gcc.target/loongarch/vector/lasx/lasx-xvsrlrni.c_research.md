# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrlrni.c

## Purpose
This file tests the immediate narrowing `xvsrlrni` LASX intrinsics. It verifies that GCC handles the combined operation correctly when the shift count is an immediate and the result is narrowed from wider source lanes into narrower destination lanes.

## Important APIs/Data Structures
- `__lasx_xvsrlrni_b_h`, `__lasx_xvsrlrni_h_w`, `__lasx_xvsrlrni_w_d`, `__lasx_xvsrlrni_d_q`: immediate narrowing intrinsics under test.
- `__m256i`: shared vector type for all inputs, outputs, and expected packed results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: the sole correctness gate after each intrinsic call.
- Immediate constants ranging from `0x0` to large values such as `0x7a`: these drive the encoded shift path rather than a runtime vector operand.

## Control Flow
- The file follows the same fixed test-case pattern used across this LASX directory:
  1. Initialize `__m256i_op0` and `__m256i_op1`.
  2. Initialize `__m256i_result`.
  3. Call one `__lasx_xvsrlrni_*` intrinsic with a literal immediate.
  4. Check the full result with `ASSERTEQ_64`.
- Compared with `xvsrlrn`, this file adds immediate coverage and includes the `d_q` form.
- `main` returns `0` after 29 assertion checks.

## Dependencies
- `lasxintrin.h` for LASX intrinsic declarations.
- `../simd_correctness_check.h` for equality assertions.
- DejaGNU options: `-mlasx` is required for the intrinsics, `-w` suppresses warning noise, and `-fno-strict-aliasing` matches the file's raw-storage initialization style.

## Integration Points
- This test sits at the intersection of two dimensions of GCC intrinsic support: immediate operands and narrowing packed outputs.
- It complements `lasx-xvsrlrn.c` by checking the immediate-encoding path and complements `lasx-xvsrlri.c` by checking the narrowing path.
- The inclusion of `d_q` expands coverage to the widest narrowing form visible in this group of files.

## Risks
- The test relies on a curated subset of immediates and values; it is strong as a regression net but not exhaustive.
- Because results are hand-authored packed vectors, subtle expected-layout errors would be hard to detect by inspection alone.
- The file validates behavior, not emitted instruction text or scheduling properties.
- As in sibling files, the setup is low-level and tied to the chosen no-strict-aliasing compile mode.

## Test/Build Signals
- Build signal: compile success with `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: 29 `ASSERTEQ_64` checks cover all tested immediate narrowing calls.
- Coverage signal: cases span zero and nonzero immediates, all-zero and all-one data, mixed bit patterns, and result vectors where only narrowed packed regions should carry nonzero output.
