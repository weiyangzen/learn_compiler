# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/sub-zerox.c

## Purpose
This file is a torture runtime/compile regression test under GCC's AVR target testsuite. The executable logic centers on sub_32_8, sub_32_16, sub_32_24, sub_24_8.

## Important APIs/Data Structures
`sub_32_8(u32 a, u8 b)`: returns/operates as `u32` and is part of the test surface.
`sub_32_16(u32 a, u16 b)`: returns/operates as `u32` and is part of the test surface.
`sub_32_24(u32 a, u24 b)`: returns/operates as `u32` and is part of the test surface.
`sub_24_8(u24 a, u8 b)`: returns/operates as `u24` and is part of the test surface.
`sub_24_16(u24 a, u16 b)`: returns/operates as `u24` and is part of the test surface.
`sub_16_8(u16 a, u8 b)`: returns/operates as `u16` and is part of the test surface.
Typedefs present: `typedef __UINT8_TYPE__ u8`; `typedef __UINT16_TYPE__ u16`; `typedef __UINT32_TYPE__ u32`.

## Control Flow
There is no standalone `main`; the file defines helper routines or a single code-shape probe that the harness compiles or links.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`compile`.
