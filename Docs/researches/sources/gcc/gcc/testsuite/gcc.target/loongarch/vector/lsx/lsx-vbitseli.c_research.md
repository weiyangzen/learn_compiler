# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitseli.c

## Purpose
This file checks the immediate-mask form of LSX bit selection. Instead of a vector mask, `__lsx_vbitseli_b` uses a constant byte mask pattern to blend two source vectors.

## Important APIs and Data Structures
- `__lsx_vbitseli_b`
- `__lsx_vpickve2gr_w` appears once as auxiliary scaffolding.
- `__m128i` vectors carry the two candidate sources and expected outputs.
- `ASSERTEQ_64` performs validation.

## Control Flow
`main` contains a small sequence of constant-mask cases. Each one writes two input vectors, invokes `__lsx_vbitseli_b(op0, op1, imm)`, and compares the result with a literal expected vector. The immediate masks vary (`0x66`, `0x5d`, `0x59`, `0x3a`, `0xaa`, `0xa4`, `0x4f`) so the file demonstrates both pass-through and mixed-source behavior on a per-byte basis.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file belongs to GCC's LoongArch LSX runtime suite and verifies immediate ternary-bitselect lowering. It complements `lsx-vbitsel.c`, which uses a vector mask operand instead of an immediate byte mask.

## Risks
- The meaning of the immediate mask is not explained inline, so maintainers must infer how the constant controls source selection.
- Coverage is limited to the byte-mask immediate form only.
- The stray extraction intrinsic is not part of the assertion path.

## Test/Build Signals
- Requires LSX intrinsic support and successful `-mlsx` compilation.
- Runtime vector comparisons are the main correctness signal.
- The varied immediates provide a useful check that operand ordering and immediate decoding are both correct.
