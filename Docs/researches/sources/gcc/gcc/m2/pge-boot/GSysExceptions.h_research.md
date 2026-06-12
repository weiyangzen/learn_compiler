# Research: sources/gcc/gcc/m2/pge-boot/GSysExceptions.h

## Purpose
This header declares the system exception initialization API that binds host faults to gm2 procedures. It is the public contract for registering runtime exception callbacks.

## Important APIs/Data Structures
The key type is `SysExceptions_PROCEXCEPTION`, a struct-wrapped function pointer taking `void *`. The only exported routine is `SysExceptions_InitExceptionHandlers`, which accepts handlers for index, range, case, invalid location, function, value/division, protection, system, coroutine, and generic exception categories.

## Control Flow
The expected flow is one-time registration of all handlers during runtime startup. After that, the implementation is responsible for invoking the appropriate callback when a signal or low-level exception occurs.

## Dependencies
The header depends on `GSYSTEM.h` and `stdbool.h`. It follows the standard generated gm2 header style and keeps the ABI surface C-compatible.

## Integration Points
This is the header paired with [GSysExceptions.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GSysExceptions.cc). Higher runtime layers must package their callbacks into the declared wrapper type before calling into the system bridge.

## Risks
The wide parameter list makes registration order-sensitive and therefore error-prone. The header also promises many exception categories, but the listed implementation only visibly wires a subset to actual host signals.

## Test/Build Signals
The main build concern is ABI stability of the callback wrapper. Runtime testing should verify that handler ordering matches the implementation’s expectations and that installed callbacks are actually reachable on supported hosts.
