# Research: sources/gcc/gcc/m2/pge-boot/GRTExceptions.h

## Purpose
This header declares the bootstrap runtime exception-handling subsystem. It provides creation and management of exception-handler blocks, raising of Modula-2 exceptions, installation/removal of handlers, and access to current exception-state metadata.

## Important APIs/data structures
- `RTExceptions_EHBlock` is an opaque exception-handler-block handle.
- `RTExceptions_ProcedureHandler` wraps a no-argument handler callback.
- `RTExceptions_Raise` records exception metadata and dispatches to the active handler.
- `SetExceptionBlock`, `GetExceptionBlock`, `InitExceptionBlock`, and `KillExceptionBlock` manage the active or standalone exception blocks.
- `PushHandler` and `PopHandler` mutate handler registrations within an exception block.
- `DefaultErrorCatch`, `BaseExceptionsThrow`, `IsInExceptionState`, `SetExceptionState`, and `SwitchExceptionState` control default behavior and state flags.
- `GetTextBuffer`, `GetTextBufferSize`, `GetNumber`, `GetBaseExceptionBlock`, `SetExceptionSource`, and `GetExceptionSource` expose block and source metadata.

## Control flow
The contract is block-oriented. Code installs or switches exception blocks, registers handlers by exception number, raises exceptions through `Raise`, and inspects the current block or exception-state flags as needed.

## Dependencies
- `GSYSTEM.h`
- `stdbool.h`

## Integration points
- `GM2RTS` routes compiler-generated runtime check failures into `Raise`.
- `GM2EXCEPTION` queries the current block through this interface.
- Language-level exception support and system exception hookups depend on the opaque block API staying stable.

## Risks
- Handler callbacks take no parameters, so all exception payload inspection must happen indirectly through the current block.
- The interface mixes "base" exception block terminology with mutable current-block access, so callers need to be precise about ownership and lifetime.
- Because block contents are opaque, buffer limits and handler-stacking behavior are only visible from the implementation.

## Test/build signals
- This header is central runtime ABI, so signature drift would have wide fallout.
- The presence of both block-switching and global state functions suggests tests should verify nesting and handler shadowing, not just one-level catch paths.
