# Research: sources/gcc/gcc/m2/mc-boot/GStdIO.h

## Purpose
`GStdIO.h` is the declaration layer for the runtime’s generic character I/O stack.

## Important APIs/Data Structures
It defines the callback wrappers `StdIO_ProcWrite` and `StdIO_ProcRead`, then declares `StdIO_Read`, `StdIO_Write`, `StdIO_PushOutput`, `StdIO_PopOutput`, `StdIO_GetCurrentOutput`, `StdIO_PushInput`, `StdIO_PopInput`, and `StdIO_GetCurrentInput`.

## Control Flow
The interface implies stack-scoped redirection: callers push a temporary handler, perform I/O through the generic entry points, and later pop back to the prior handler.

## Dependencies
The header only relies on the standard generated preamble.

## Integration Points
String I/O, diagnostic redirection, and any alternate backend that wants to intercept character traffic depend on this header. It is effectively the glue between low-level device I/O and higher-level formatted runtime routines.

## Risks
The callback wrappers carry raw function pointers without context objects, so any stateful backend has to close over globals. The fixed-stack discipline and fatal underflow/overflow behavior are not obvious from the declarations alone.

## Test/Build Signals
This is a small declaration header. Compatibility hinges on the callback-wrapper layout matching the implementation and consumers.
