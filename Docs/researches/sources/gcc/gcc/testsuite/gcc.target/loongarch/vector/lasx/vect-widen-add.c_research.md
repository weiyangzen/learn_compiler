# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-widen-add.c

## Purpose
This file checks widening-add idiom recognition from 16-bit inputs to 32-bit outputs for both signed and unsigned cases under LASX.

## Important APIs/Data Structures
- `wide_uadd(uint32_t *foo, uint16_t *a, uint16_t *b)`.
- `wide_sadd(int32_t *foo, int16_t *a, int16_t *b)`.
- Expected instructions are `xvaddwev.w.h`, `xvaddwod.w.h`, `xvaddwev.w.hu`, and `xvaddwod.w.hu`.

## Control Flow
- Each function loops over `SIZE` elements and performs a simple widened addition assignment.
- GCC should split even and odd lanes into the dedicated widening-add instruction family.

## Dependencies
- `<stdint.h>`.
- `-O3 -mlasx`.

## Integration Points
- Auto-vectorization and idiom-selection test for widening arithmetic.
- Part of a trio with corresponding widen-mul and widen-sub files.

## Risks
- Presence of the instructions does not prove the whole loop vectorized optimally.
- Instruction-choice checks are sensitive to backend strategy changes.

## Test/Build Signals
- Positive assembler scans for all four signed/unsigned even/odd widening-add forms.
- Compile-only.
