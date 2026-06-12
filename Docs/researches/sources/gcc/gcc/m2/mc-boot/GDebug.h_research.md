# Research: sources/gcc/gcc/m2/mc-boot/GDebug.h
## Purpose
This header defines the public debugging interface for generated Modula-2 code.

## Important APIs/Data Structures
It declares `Debug_Halt` and `Debug_DebugString`. There are no public structs or enums.

## Control Flow
There is no runtime flow in the header; it only publishes declarations with comments describing expected behavior.

## Dependencies
It includes `config.h`, `system.h`, and `stdbool.h`.

## Integration Points
`GDebug.cc` implements the API. Other modules can use it for diagnostic output without depending on libc varargs formatting.

## Risks
Because the interface is string-buffer based, callers are responsible for accurate `_high` values and nul termination conventions.

## Test/Build Signals
This is a standard generated header with no inline tests or compile-time validation.
