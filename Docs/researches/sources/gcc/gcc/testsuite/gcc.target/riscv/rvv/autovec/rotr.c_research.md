# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/rotr.c

## Purpose
This compile-only regression case checks recognition of a byte-rotation/byte-swap style loop that should map cleanly onto RVV bit-manipulation support instead of staying scalar.

## Important APIs/data structures
Functions under test: d. Named types/helpers: a. File-scope state includes a, c, e.

## Control flow
The function walks a short array, reads each 16-bit element through a pointer, rotates or swaps the bytes with shifts and masks, and writes the transformed value back in place. Visible structure counts: 2 loop construct(s), 0 conditional construct(s), 0 `goto` use(s).

## Dependencies
The source is largely self-contained and relies mainly on the GCC C front end plus the DejaGnu testsuite harness.

## Integration points
The test is compiled with `-march=rv64gcv_zvbb`, so it sits at the boundary between the vectorizer and the RVV bit-manipulation extension. The source shape is intentionally compact to isolate the lowering pattern.

## Risks
Alias assumptions on the `void*`-backed storage and exact recognition of the rotation idiom are the main risks. Missing the pattern usually leaves scalar code; miscompiling it corrupts element byte order.

## Test/build signals
2 inline dg directive(s) drive harness mode, target gating, and pattern checks. Visible size signals: 13 source lines, 2 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
