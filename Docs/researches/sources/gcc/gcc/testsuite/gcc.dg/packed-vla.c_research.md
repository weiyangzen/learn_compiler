# Research: sources/gcc/gcc/testsuite/gcc.dg/packed-vla.c

## Purpose
Checks that a packed struct containing a variable-length array member has the same size as the fixed-length analogue when the bound matches.

## Important APIs/Data Structures
- Types/classes: `bar`, `foo`.
- Key callable symbols: `printf`, `abort`, `func`, `main`.

## Control Flow
Most behavior is encoded by small runtime checks: helper code mutates packed objects, computes sizes or offsets, and `main` aborts if layout assumptions fail.

## Dependencies
- Key harness options: `/* { dg-options "" } */`.

## Integration Points
- Integration point: front-end layout rules for `packed`, `aligned`, bit-fields, VLAs, and `#pragma pack`.

## Risks
- Layout-sensitive expectations can vary across ABIs if target gating is wrong, especially around bit-fields, alignment defaults, and packing pragmas.

## Test/Build Signals
- Harness mode: `run`.
