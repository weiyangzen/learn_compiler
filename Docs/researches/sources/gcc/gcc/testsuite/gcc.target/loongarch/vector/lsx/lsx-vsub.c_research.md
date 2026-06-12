# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsub.c

## Purpose
This file validates ordinary LSX vector subtraction without saturation. It spans byte, halfword, word, doubleword, and quadword-style subtraction cases to make sure raw wraparound semantics are preserved.

## Important APIs/Data Structures
The file uses `__m128i` and `ASSERTEQ_64`. The tested intrinsics are `__lsx_vsub_b`, `__lsx_vsub_h`, `__lsx_vsub_w`, `__lsx_vsub_d`, and `__lsx_vsub_q`; it also uses `__lsx_vpickve2gr_wu` once for scalar lane extraction.

## Control Flow
`main` is a linear chain of vector test cases. Each case sets the inputs via literal stores, calls one subtraction intrinsic, and checks the exact bit pattern of the output vector.

## Dependencies
This file depends on the shared LSX assertion header and on `<lsxintrin.h>`. The compile options again assume an LSX-capable target and suppress aliasing concerns created by the initialization style.

## Integration Points
The test sits on the core arithmetic builtin expansion path for the LoongArch backend. The inclusion of `vsub_q` is useful because it touches wider subtraction lowering than the usual byte-to-doubleword modes.

## Risks
Wraparound arithmetic can mask mistakes if the expected values are not carefully chosen, so the literal corpus is the main defense against silent miscompiles. The test checks semantic output only and does not constrain instruction selection.

## Test/Build Signals
The DejaGNU signal is successful compilation with `-mlsx -w -fno-strict-aliasing`. Runtime success is `main` returning 0 without `ASSERTEQ_64` finding any lane mismatch.
