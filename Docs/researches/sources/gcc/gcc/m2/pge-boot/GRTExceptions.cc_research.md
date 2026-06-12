# Research: sources/gcc/gcc/m2/pge-boot/GRTExceptions.cc

## Purpose
This file implements GNU Modula-2's bootstrap exception runtime. It maintains the active exception block, stores formatted exception text, supports stacked handlers per exception number, bridges system exceptions into Modula-2 exceptions, and ultimately dispatches through `throw` or fatal reporting.

## Important APIs/data structures
- `RTExceptions__T1` is the concrete exception block: fixed text buffer, current exception number, handler list sentinel, and a link used for the free list.
- `RTExceptions__T3` is a handler node: callback, exception number, left/right links in the active handler list, and `stack` for shadowed handlers of the same number.
- Global state includes `inException`, `freeHandler`, `freeEHB`, `currentEHB`, and `currentSource`.
- Helper routines `findHandler`, `InvokeHandler`, `DoThrow`, `addFile`, `addStr`, and `addNum` implement core dispatch and message assembly.

## Control flow
- `Init` constructs an initial exception block, installs default "throw" handlers for every `M2EXCEPTION_*` value, and registers bridges from `SysExceptions_InitExceptionHandlers`.
- `RTExceptions_Raise` stores the exception number into the current block, formats a two-line `file:line:column` message into the fixed text buffer, and then calls `InvokeHandler`.
- `InvokeHandler` looks up the current exception number in the active block. If no handler is found it throws the exception number directly; otherwise it calls the registered handler and then halts if that handler returns.
- `PushHandler` supports shadowing: if a handler for the same number already exists, the old one is removed from the visible list and stacked beneath the new one.
- `PopHandler` removes the visible handler and restores the stacked predecessor if one exists.
- `DefaultErrorCatch` writes the current text buffer to stderr and halts.
- `TidyUp` reclaims the active exception block and all free-list nodes on module finalization.

## Dependencies
- `GStorage.h` and `Gmcrts.h`
- `GASCII.h`, `GStrLib.h`, `GSYSTEM.h`, `Glibc.h`
- `GM2RTS.h`, `GSysExceptions.h`, and `GM2EXCEPTION.h`
- External `throw(unsigned int)` support

## Integration points
- `GM2RTS` raises typed runtime exceptions through this subsystem.
- `GM2EXCEPTION` reads exception numbers from the active block.
- `GSysExceptions` installs low-level fault bridges that call helpers such as `indexf`, `range`, and `invalidloc`.
- Any language-level catch mechanism depends on the handler-shadowing semantics in `PushHandler`/`PopHandler`.

## Risks
- The implementation is globally stateful and not thread-safe; `currentEHB`, `currentSource`, and `inException` are process-wide.
- Exception text is limited to `MaxBuffer` bytes and silently truncates when full.
- `GetBaseExceptionBlock` returns the current block, not a separately preserved immutable base block, so the name can mislead callers.
- The code assumes `currentEHB` is valid when raising; a broken initialization sequence would likely crash before diagnostics are emitted.
- Dispatch relies on an external `throw` function, so platform/toolchain support for that symbol is part of the runtime contract.

## Test/build signals
- Handler shadowing/restoration is the most subtle internal behavior and should be tested explicitly.
- The fixed diagnostic buffer and `stripPath` logic make message-format tests valuable, especially for long filenames.
- `_M2_RTExceptions_init` and `_fini` show that this module owns substantial global runtime state and cleanup, not just transient helper functions.
