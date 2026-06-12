# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmax-2.c

## Purpose
This source validates the unsigned LASX vector maximum intrinsics. It complements `lasx-xvmax-1.c` by checking that GCC treats elements as unsigned for byte, halfword, word, and doubleword max operations.

## Important APIs/Data Structures
- `__m256i` is used for operand and expected-result vectors.
- `__lasx_xvmax_bu`, `__lasx_xvmax_hu`, `__lasx_xvmax_wu`, and `__lasx_xvmax_du` are the unsigned max intrinsics under test.
- `ASSERTEQ_64` compares the expected and actual vectors at 64-bit granularity.

## Control Flow
- `main` is a linear chain of independent test cases.
- For each case, packed 64-bit literals are written into the vector variables, the unsigned max intrinsic is invoked, and the output is asserted.
- The file groups cases by element width: unsigned byte first, then unsigned halfword, unsigned word, and unsigned doubleword.
- Several cases intentionally use high-bit-set values such as `0xff`, `0x8000`, or `0xffffffffffffffff` so the unsigned interpretation differs from the signed one.

## Dependencies
- `lasxintrin.h` provides LASX intrinsic declarations.
- `../simd_correctness_check.h` provides the comparison macro.
- `-mlasx -w -fno-strict-aliasing` is required to enable the ISA, suppress warnings, and tolerate the vector initialization idiom based on aliasing through `unsigned long *`.

## Integration Points
- This file is part of GCC's LoongArch LASX runtime intrinsic validation suite.
- It exercises builtin lowering and backend semantics for unsigned comparisons, which is a distinct integration path from the signed `xvmax_*` family.
- Together with the signed counterpart file, it helps catch regressions where operand interpretation or mode selection is wrong for one width but not others.

## Risks
- The test only checks functional outputs for specific constants; it does not ensure broad combinational coverage or inspect generated assembly.
- Packed-literal initialization makes lane interpretation non-obvious, especially when reading unsigned byte and halfword expectations from 64-bit words.
- Duplicate-looking zero cases provide regression stability but reduce density of unique semantic scenarios per line of source.

## Test/Build Signals
- Passing runs show that each unsigned max intrinsic returns the expected per-lane maxima.
- A failing `ASSERTEQ_64` pinpoints the line containing the mismatched intrinsic call.
- Build failures would likely surface if LASX support, builtin names, or target flags change incompatibly.
