# Research: sources/gcc/gcc/m2/pge-boot/GStdIO.cc

## Purpose
This file implements a pluggable character I/O dispatch layer for gm2 code. It allows higher layers to read and write through the current handler rather than binding directly to a concrete device function.

## Important APIs/Data Structures
Two fixed-size stacks hold `StdIO_ProcWrite` and `StdIO_ProcRead` handlers, each with a maximum depth of 40. Public entry points are `StdIO_Read`, `StdIO_Write`, `StdIO_PushOutput`, `StdIO_PopOutput`, `StdIO_GetCurrentOutput`, `StdIO_PushInput`, `StdIO_PopInput`, and `StdIO_GetCurrentInput`.

## Control Flow
`StdIO_Read` and `StdIO_Write` dispatch through the top of their respective stacks. Push operations increment the stack pointer after a bounds check, pop operations decrement after an underflow check, and `_M2_StdIO_init` seeds the stacks with `IO_Write` and `IO_Read` so ordinary clients have a default handler pair.

## Dependencies
The implementation depends on `GIO.h` for the concrete default handlers, `GM2RTS.h` for `M2RTS_HALT`, and `Gmcrts.h` for the exception helpers inserted by generated code. It uses only in-process static storage and no heap allocation.

## Integration Points
This module is the indirection point used by higher-level text modules such as `StrIO`. Any gm2 subsystem that wants to redirect console, file, or buffered character traffic can push replacement handlers here.

## Risks
The interface hard-fails with `M2RTS_HALT(-1)` on stack overflow or underflow, so misuse is fatal. The fixed-depth stacks may also be too small for deeply nested I/O redirection, and the generated unreachable `ReturnException` tail code is dead but distracting during maintenance.

## Test/Build Signals
Initialization order matters because the stacks are invalid until `_M2_StdIO_init` runs. Good tests should cover nested push/pop behavior, default dispatch to `IO_Read`/`IO_Write`, and fatal paths for overflow and underflow.
