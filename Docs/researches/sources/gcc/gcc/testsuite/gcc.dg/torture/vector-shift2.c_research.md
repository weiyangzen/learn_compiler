# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vector-shift2.c

## Purpose
This file is a GCC testsuite vector-lowering regression for `vector-shift2.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It focuses on vector type lowering, builtin shuffle semantics, or permutation canonicalization that previously triggered wrong-code or ICE regressions.

## Important APIs/data structures
- Macro fixtures or symbolic constants: vector, vidx, schar, uchar, ch14, ch1, chm1.
- GCC attributes that materially shape the testcase: vector_size((elcount)*sizeof(type)))) type #define vidx(type, vec, idx) (*((type *) &(vec) + idx)) #define schar signed char #define uchar unsigned char #define ch14 1,2,3,4 #define ch1 1,1,1,1 #define chm1 -1,-1,-1,-1 int main (int argc, char *argv[]) { vector(16, uchar) vuchar = { ch14, ch14, ch14, ch14}; vector(16, schar) vchar0 = { ch1, ch1, ch1, ch1}; vector(16, schar) vchar1 = { chm1, chm1, chm1, chm1}; vector(16, schar) i1, i2, i3; vector(16, uchar) u1, u2, u3; i1 = vchar1<< vchar0; if (vidx(schar, i1, 0) != ((schar)-1 << (schar)1)) __builtin_abort (); if (vidx(schar, i1, 1) != ((schar)-1 << (schar)1)) __builtin_abort (); if (vidx(schar, i1, 2) != ((schar)-1 << (schar)1)) __builtin_abort (); if (vidx(schar, i1, 3) != ((schar)-1 << (schar)1)) __builtin_abort (); u1 = vuchar << vchar0; if (vidx(uchar, u1, 0) != ((uchar)1 << (schar)1)) __builtin_abort (); if (vidx(uchar, u1, 1) != ((uchar)2 << (schar)1)) __builtin_abort (); if (vidx(uchar, u1, 2) != ((uchar)3 << (schar)1)) __builtin_abort (); if (vidx(uchar, u1, 3) != ((uchar)4 << (schar)1)) __builtin_abort (); i2 = vchar1 >> vuchar; if (vidx(schar, i2, 0) != ((schar)-1 >> (uchar)1)) __builtin_abort (); if (vidx(schar, i2, 1) != ((schar)-1 >> (uchar)2)) __builtin_abort (); if (vidx(schar, i2, 2) != ((schar)-1 >> (uchar)3)) __builtin_abort (); if (vidx(schar, i2, 3) != ((schar)-1 >> (uchar)4)) __builtin_abort (); vchar1 >>= vuchar; vuchar <<= vchar0; vuchar <<= vchar1; return 0; }.
- GCC builtins referenced directly: __builtin_abort.

## Control flow
Visible statement structure includes 12 `if`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode.

## Dependencies
Builtin semantics matter for __builtin_abort. Attribute parsing and propagation matter via vector_size((elcount)*sizeof(type)))) type #define vidx(type, vec, idx) (*((type *) &(vec) + idx)) #define schar signed char #define uchar unsigned char #define ch14 1,2,3,4 #define ch1 1,1,1,1 #define chm1 -1,-1,-1,-1 int main (int argc, char *argv[]) { vector(16, uchar) vuchar = { ch14, ch14, ch14, ch14}; vector(16, schar) vchar0 = { ch1, ch1, ch1, ch1}; vector(16, schar) vchar1 = { chm1, chm1, chm1, chm1}; vector(16, schar) i1, i2, i3; vector(16, uchar) u1, u2, u3; i1 = vchar1<< vchar0; if (vidx(schar, i1, 0) != ((schar)-1 << (schar)1)) __builtin_abort (); if (vidx(schar, i1, 1) != ((schar)-1 << (schar)1)) __builtin_abort (); if (vidx(schar, i1, 2) != ((schar)-1 << (schar)1)) __builtin_abort (); if (vidx(schar, i1, 3) != ((schar)-1 << (schar)1)) __builtin_abort (); u1 = vuchar << vchar0; if (vidx(uchar, u1, 0) != ((uchar)1 << (schar)1)) __builtin_abort (); if (vidx(uchar, u1, 1) != ((uchar)2 << (schar)1)) __builtin_abort (); if (vidx(uchar, u1, 2) != ((uchar)3 << (schar)1)) __builtin_abort (); if (vidx(uchar, u1, 3) != ((uchar)4 << (schar)1)) __builtin_abort (); i2 = vchar1 >> vuchar; if (vidx(schar, i2, 0) != ((schar)-1 >> (uchar)1)) __builtin_abort (); if (vidx(schar, i2, 1) != ((schar)-1 >> (uchar)2)) __builtin_abort (); if (vidx(schar, i2, 2) != ((schar)-1 >> (uchar)3)) __builtin_abort (); if (vidx(schar, i2, 3) != ((schar)-1 >> (uchar)4)) __builtin_abort (); vchar1 >>= vuchar; vuchar <<= vchar0; vuchar <<= vchar1; return 0; }. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/vector-shift2.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 61 source lines, 1756 bytes, 1 `dg-do` marker(s), builtin coverage, attribute coverage.
