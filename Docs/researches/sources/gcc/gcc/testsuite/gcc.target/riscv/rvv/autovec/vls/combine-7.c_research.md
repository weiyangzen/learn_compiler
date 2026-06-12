# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/combine-7.c

## Purpose
This compile-only VLS autovec test checks that contiguous combine patterns over double vectors are lowered with RVV slide-up operations.

## Important APIs/Data Structures
- The file includes `def.h` and uses `DEF_COMBINE` as its generator macro.
- Each macro invocation spells out an explicit lane-origin pattern using `x` and `y` tokens.
- Vector sizes scale upward until they hit the fixed-length budget for the chosen element width.

## Control Flow
The generated functions conceptually assemble a result vector whose early lanes come from one input and later lanes from the other. GCC should recognize the contiguous insertion pattern and lower it to slide-up instructions instead of more general gathers or merges. The masks join contiguous double-precision lanes from `x` then `y`, and the final scans expect 4 `vslideup.vx` and 4 `vslideup.vi` instructions.

## Dependencies
- Includes "def.h".
- Requires RVV with `-mrvv-max-lmul=m8` and optimized compilation.
- Depends on the opaque `DEF_COMBINE` implementation from `def.h` for the actual per-lane source expression.

## Integration Points
These files exercise the RVV combine recognizer in the VLS autovec suite and provide type-specific regression coverage for contiguous source-slice concatenation.

## Risks
- Only code shape is checked, so a semantically wrong but shape-preserving transformation would evade this file alone.
- Very large explicit lane lists make the source hard to maintain and easy to perturb accidentally.
- Backend instruction selection changes can shift the immediate-vs-register slide split.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8" } */`
- `/* { dg-final { scan-assembler-times {vslideup\.vx} 4 } } */`
- `/* { dg-final { scan-assembler-times {vslideup\.vi} 4 } } */`
