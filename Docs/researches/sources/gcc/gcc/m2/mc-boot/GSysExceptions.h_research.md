# Research: sources/gcc/gcc/m2/mc-boot/GSysExceptions.h

## Purpose
This header defines the exception-handler registration interface for the GNU Modula-2 runtime. It gives lower-level libraries a way to install procedure callbacks for language and runtime exception categories.

## Important APIs/Data Structures
The notable data structure is `SysExceptions_PROCEXCEPTION`, a wrapper struct around a `void (*)(void *)` callback. The single exported API, `SysExceptions_InitExceptionHandlers`, accepts one handler wrapper for each exception class: index, range, case, invalid location, function, whole-value, whole-divide, real-value, real-divide, complex-value, complex-divide, protection, system, coroutine, and general exception.

## Control Flow
The header contains declarations only. Conceptually, control starts with a one-shot initialization call that seeds a global handler table inside the unseen implementation, after which the runtime would dispatch specific exception classes through the stored procedure objects.

## Dependencies
It includes `GSYSTEM.h` plus the common generated header boilerplate from `config.h`, `system.h`, and `<stdbool.h>`. No other local headers are required because the callback surface is intentionally opaque.

## Integration Points
This file is a contract boundary between language runtime code that raises categorized faults and embedding code that wants custom exception behavior. The procedure-wrapper style matches other Modula-2 generated interfaces where procedure values are passed as structs rather than naked function pointers.

## Risks
Because only the declaration is visible in the allowed scope, lifecycle, storage duration, null-handler behavior, and thread-safety are unknown. The use of `void *` callback context means type safety is entirely by convention. The wide positional parameter list is also easy to misuse because it relies on callers matching each exception slot exactly.

## Test/Build Signals
The generated banner indicates the file comes from `SysExceptions.def`, so research or fixes should trace back to the source definition or implementation unit, not this header. The absence of inline helpers or macros suggests all real behavior is centralized elsewhere, which is a build signal that this file is pure ABI surface.
