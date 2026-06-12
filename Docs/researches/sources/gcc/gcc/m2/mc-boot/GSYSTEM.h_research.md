# Research: sources/gcc/gcc/m2/mc-boot/GSYSTEM.h

## Purpose
`GSYSTEM.h` declares runtime helpers for multiword `SHIFT` and `ROTATE` operations used by the Modula-2 `SYSTEM` module when the compiler cannot inline the operation.

## Important APIs/Data Structures
It defines the compile-time constants `SYSTEM_BITSPERBYTE` and `SYSTEM_BYTESPERWORD`, and declares `SYSTEM_ShiftVal`, `SYSTEM_ShiftLeft`, `SYSTEM_ShiftRight`, `SYSTEM_RotateVal`, `SYSTEM_RotateLeft`, and `SYSTEM_RotateRight`.

## Control Flow
There is no implementation in the provided subset. The exported API implies that callers pass source and destination word arrays plus total set size and shift/rotate amounts.

## Dependencies
This header only depends on the generated runtime preamble.

## Integration Points
Headers such as `GM2RTS.h`, `GStorage.h`, and `GSelective.h` include `GSYSTEM.h`, which makes it a common low-level dependency in the generated runtime. Compiler-generated code for large set operations is another likely consumer.

## Risks
The header hardcodes `SYSTEM_BYTESPERWORD` as `4`, which bakes in an assumption about runtime word width. If the backing implementation or target ABI differs, this interface becomes a portability pressure point.

## Test/Build Signals
Because the implementation is not part of the listed files, only declaration-level build checks are visible here. Runtime tests would need to verify shifts and rotations across word boundaries.
