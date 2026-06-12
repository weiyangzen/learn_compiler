# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vneg.c

## Purpose
Validates per-lane arithmetic negation for byte, halfword, word, and doubleword LSX intrinsics. The file targets two’s-complement behavior over zeros, ones, all-ones, partial-width payloads, and minimum-value style patterns where negation may preserve the original lane due to overflow rules.

## Important APIs/Data Structures
- `__lsx_vneg_b`, `__lsx_vneg_h`, `__lsx_vneg_w`, `__lsx_vneg_d`
- `__m128i` vectors for source and expected result
- `ASSERTEQ_64`

## Control Flow
`main()` walks through a long series of unary test cases. Each case writes a single source vector, writes the expected two’s-complement negation result for the selected lane width, calls the intrinsic, and asserts. The file interleaves widths heavily, reflecting accumulation of regression examples rather than a didactic layout.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This source is the unary arithmetic counterpart to the binary arithmetic tests in the same folder. It validates that LSX intrinsic lowering preserves lane width during negation and does not accidentally widen or reinterpret elements.

## Risks
- Cases like negating `0x80` byte lanes or `0x80000000` word lanes rely on wraparound two’s-complement behavior, which is correct for vector instructions but easy to misread.
- The dense sequence of cases makes semantic grouping difficult for future audits.

## Test/Build Signals
- Needs LSX support during compilation and execution.
- `ASSERTEQ_64` with `__LINE__` provides precise failure localization across many unary cases.
