# Research: sources/gcc/gcc/m2/mc-boot/GRTExceptions.cc

## Purpose
`GRTExceptions.cc` is the runtime exception manager for this subset. It owns exception blocks, handler registration, message-buffer construction, default reporting, and the bridge from low-level system traps into Modula-2 exceptions.

## Important APIs/Data Structures
The central opaque block stores a text buffer, the active exception number, a handler list, and a freelist link. Handlers are list nodes containing a callback wrapper, exception number, left/right links, and a stacked previous handler. Globals include `inException`, freelists for handlers and blocks, `currentEHB`, and `currentSource`. Exported APIs cover raising, installing/removing handlers, querying the active block, toggling exception state, and retrieving the base block.

## Control Flow
`Init` creates the base exception block, installs throw-on-exception handlers for all `M2EXCEPTION` values, and registers system exception callbacks through `SysExceptions_InitExceptionHandlers`. `RTExceptions_Raise` populates the current block’s text buffer with file/line/column/function/message text and then calls `InvokeHandler`. `InvokeHandler` either dispatches a matching handler or throws the numeric exception upward. `PushHandler` overlays a new handler while preserving any prior one on a stack; `PopHandler` restores the previous handler if present. `TidyUp` releases the freelists at module shutdown.

## Dependencies
This file depends on `GStorage`, `Gmcrts`, `GASCII`, `GStrLib`, `GSYSTEM`, `Glibc`, `GM2RTS`, `GSysExceptions`, and `GM2EXCEPTION`.

## Integration Points
`GM2RTS.cc` routes language runtime failures into `RTExceptions_Raise`. System fault integration comes from `SysExceptions_InitExceptionHandlers`, which means hardware or OS-level faults can be translated into the same handler mechanism. Clients can also retrieve the text buffer and exception source for higher-level reporting.

## Risks
Exception state is global rather than thread-local. Message construction silently truncates once `MaxBuffer` is reached. Handler lookup is linear. The code mixes generated C++ with an external `throw(unsigned int)` ABI from `Gmcrts`, so language-boundary assumptions are important. Freelist manipulation is unsynchronized.

## Test/Build Signals
The file has explicit `_M2_RTExceptions_init` and `_M2_RTExceptions_fini` hooks and nontrivial cleanup logic. High-value tests include nested handler push/pop behavior, default catch output, system exception mapping, and buffer truncation.
