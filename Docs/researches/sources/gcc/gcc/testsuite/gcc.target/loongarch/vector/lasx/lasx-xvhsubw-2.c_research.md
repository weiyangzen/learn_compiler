# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvhsubw-2.c

## Purpose
This runtime LASX correctness test is the unsigned companion to `lasx-xvhsubw-1.c`. It validates `__lasx_xvhsubw_hu_bu`, `__lasx_xvhsubw_wu_hu`, `__lasx_xvhsubw_du_wu`, and `__lasx_xvhsubw_qu_du` across zero-filled, all-one, mixed-width, and edge-value inputs.

## Important APIs/Data Structures
- `__m256i` carries every source, expected, and produced vector value.
- The tested intrinsics are `__lasx_xvhsubw_hu_bu`, `__lasx_xvhsubw_wu_hu`, `__lasx_xvhsubw_du_wu`, and `__lasx_xvhsubw_qu_du`.
- `ASSERTEQ_64` is used after every intrinsic call to compare the full 256-bit result image.
- The extra vector and scalar declarations are present, but only `__m256i`, `int`, and `long` temporaries matter to actual execution.

## Control Flow
- `main` is fully linear and organized as a long list of constant test vectors.
- Each block initializes source vectors via 64-bit stores, fills an expected result vector, executes one unsigned widening-subtract intrinsic, and asserts the match immediately.
- The file walks upward through unsigned widening levels from byte-to-halfword to doubleword-to-quadword-style packing.
- Later cases emphasize wraparound-sensitive unsigned patterns such as `0xffff...`, `0x8000`, and mixed positive constants.

## Dependencies
- DejaGnu compile flags: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for the LASX intrinsic interfaces.
- `../simd_correctness_check.h` for runtime comparisons.
- Hardware or simulator support for executing LASX test programs.

## Integration Points
- Complements the signed `xvhsubw` file by covering the unsigned builtin family in the same testsuite style.
- Confirms that GCC preserves unsigned semantics while widening intermediate lanes.
- Shares the same runtime harness and reporting path as the surrounding LoongArch vector intrinsic tests.

## Risks
- No assembler scan confirms the exact instruction form selected by the backend.
- Immediate understanding of the unsigned lane behavior depends on reading constant patterns rather than comments or helper abstractions.
- Invalid operands or unsupported immediate combinations are not tested because the file is focused on valid runtime semantics only.

## Test/Build Signals
- Success means all `ASSERTEQ_64` checks pass and `main` returns `0`.
- The mixture of zero, all-one, and partially populated source lanes gives broad smoke coverage for unsigned widening-subtract lowering.
- There are no compile-only `dg-final` checks here; this file is purely a runtime oracle.
