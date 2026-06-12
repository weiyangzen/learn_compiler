# Research: sources/gcc/gcc/testsuite/gcc.dg/pack-test-5.c

## Purpose
Runtime regression that packed aggregate layout takes precedence over the aligned attribute on a field type.

## Important APIs/Data Structures
- Types/classes: `takes`, `A`, `B`.
- Key callable symbols: `abort`, `main`.

## Control Flow
Most behavior is encoded by small runtime checks: helper code mutates packed objects, computes sizes or offsets, and `main` aborts if layout assumptions fail.

## Dependencies
- Key harness options: `-mno-ms-bitfields`.

## Integration Points
- Integration point: front-end layout rules for `packed`, `aligned`, bit-fields, VLAs, and `#pragma pack`.

## Risks
- Layout-sensitive expectations can vary across ABIs if target gating is wrong, especially around bit-fields, alignment defaults, and packing pragmas.

## Test/Build Signals
- Harness mode: `run`.
