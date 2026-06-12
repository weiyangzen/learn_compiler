# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-widen-sub.c

## Purpose
This file checks widening subtraction from 16-bit inputs to 32-bit outputs, again in both signed and unsigned forms.

## Important APIs/Data Structures
- `wide_usub(uint32_t *foo, uint16_t *a, uint16_t *b)`.
- `wide_ssub(int32_t *foo, int16_t *a, int16_t *b)`.
- Expected instructions are `xvsubwev.w.h`, `xvsubwod.w.h`, `xvsubwev.w.hu`, and `xvsubwod.w.hu`.

## Control Flow
- Each function loops over `SIZE` elements and assigns a widened difference.
- GCC should map this to even-lane and odd-lane widening subtract operations.

## Dependencies
- `<stdint.h>`.
- `-O3 -mlasx`.

## Integration Points
- Third member of the widening arithmetic test trio.
- Reinforces recognition of signedness-sensitive vector arithmetic idioms.

## Risks
- Strict assembly expectations can reject alternative valid implementations.
- No runtime verification of the numerical results is performed here.

## Test/Build Signals
- Positive assembler scans for all four widening subtract forms.
- Compile-only.
