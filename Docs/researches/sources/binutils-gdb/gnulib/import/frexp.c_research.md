# Research: sources/binutils-gdb/gnulib/import/frexp.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/frexp.c`
Purpose: portable implementation of `frexp`/`frexpl` via repeated power-of-two scaling rather than bit punning. It handles NaN, infinity, zero, sign, and exact exponent extraction with bounded loops.

Important symbols: `FUNC`, `DOUBLE`, `ISNAN`, `BEGIN_ROUNDING`, `END_ROUNDING`, `pow2[64]`, `powh[64]`. Long-double mode uses `fpucw.h` to force safe rounding precision.

Dependencies: `<math.h>`, `<float.h>`, `isnand-nolibm.h` or `isnanl-nolibm.h`, optionally `fpucw.h`. Integration role is numeric portability when libc `frexp`/`frexpl` are missing or untrusted.

Risks/study notes: comments admit assumptions around `FLT_RADIX == 2`; other radices may only guarantee `mantissa <= 1.0`, not `< 1.0`. The algorithm avoids denormalization during scaling, which is the key numerical subtlety.
