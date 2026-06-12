# Research: sources/gcc/gcc/testsuite/gcc.dg/packed-array.c

## Purpose
Runtime regression ensuring array indexing through packed nested structs still loads the expected halfword member values.

## Important APIs/Data Structures
- Types/classes: `usb_interface_descriptor`, `usb_device`.
- Key callable symbols: `printf`, `foo`, `usb_set_maxpacket`, `main`.

## Control Flow
Most behavior is encoded by small runtime checks: helper code mutates packed objects, computes sizes or offsets, and `main` aborts if layout assumptions fail.

## Dependencies
- Key harness options: `-O2 -fno-inline`.

## Integration Points
- Integration point: front-end layout rules for `packed`, `aligned`, bit-fields, VLAs, and `#pragma pack`.

## Risks
- Layout-sensitive expectations can vary across ABIs if target gating is wrong, especially around bit-fields, alignment defaults, and packing pragmas.

## Test/Build Signals
- Harness mode: `run`.
