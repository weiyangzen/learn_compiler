# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsle-2.c

## Purpose
This file is the unsigned companion to `lasx-xvsle-1.c`. It validates unsigned less-than-or-equal comparisons for byte, halfword, word, and doubleword lane widths by checking the exact mask vectors returned by LASX intrinsics.

## Important APIs and data structures
- `__lasx_xvsle_bu`, `__lasx_xvsle_hu`, `__lasx_xvsle_wu`, `__lasx_xvsle_du`: unsigned compare intrinsics under test.
- `__m256i`: used for both operand vectors and expected compare-mask vectors.
- `ASSERTEQ_64(__LINE__, expected, actual)`: the per-case correctness gate.

The unsigned suffixes matter here because many cases intentionally use bit patterns that would read differently under signed interpretation, especially all-ones values and high-bit-set lanes.

## Control flow
`main()` is a straight sequence of hand-authored cases:
- initialize operand lanes using 64-bit chunk stores;
- initialize the expected mask vector;
- call one unsigned `xvsle` intrinsic;
- assert exact equality.

The case ordering is width-based:
- byte unsigned comparisons first;
- then halfword unsigned;
- then word unsigned;
- then doubleword unsigned.

The source intentionally includes cases where zero is compared against large unsigned values, and cases where `0xffff...` lanes should be treated as maximal unsigned values instead of negative signed values.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

As in sibling files, some declared locals are unused and appear to come from a shared template.

## Integration points
This file integrates as the unsigned `xvsle` regression in GCC's LoongArch LASX testsuite. It complements the signed version and helps ensure that:
- the correct builtin variant is selected by name;
- unsigned comparison semantics are preserved through code generation;
- result masks match the LASX compare contract expected by downstream vector code.

## Risks
- The semantic difference from the signed file is critical but only visible through constants and expected masks; a casual reader can miss it.
- Example-based testing leaves gaps for values not explicitly enumerated.
- Raw lane stores make cases dense and mechanically precise, but low-level to review.
- Because the test uses runtime equality only, it does not separately diagnose whether a failure comes from instruction selection or execution semantics.

## Test/build signals
- Strong signal: all unsigned width variants `bu`, `hu`, `wu`, and `du` are present.
- Strong signal: cases use values that distinguish unsigned from signed interpretation.
- Build signal: LASX is required through `-mlasx`.
- Runtime signal: success is encoded by reaching `return 0` after all `ASSERTEQ_64` checks.
