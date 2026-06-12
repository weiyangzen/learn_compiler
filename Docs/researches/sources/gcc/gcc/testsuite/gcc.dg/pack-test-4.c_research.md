# Research: sources/gcc/gcc/testsuite/gcc.dg/pack-test-4.c

## Purpose
Runtime regression for packed bitfields plus a following byte-sized field, ensuring the trailing field does not overlap the packed bitfield storage byte.

## Important APIs/Data Structures
- Key callable symbols: `abort`, `main`.

## Control Flow
Most behavior is encoded by small runtime checks: helper code mutates packed objects, computes sizes or offsets, and `main` aborts if layout assumptions fail.

## Dependencies
- Key harness options: `{ dg-options "" }`.

## Integration Points
- Integration point: front-end layout rules for `packed`, `aligned`, bit-fields, VLAs, and `#pragma pack`.

## Risks
- Layout-sensitive expectations can vary across ABIs if target gating is wrong, especially around bit-fields, alignment defaults, and packing pragmas.

## Test/Build Signals
- Harness mode: `run`.
