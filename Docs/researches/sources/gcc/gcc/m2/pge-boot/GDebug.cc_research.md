# Research: sources/gcc/gcc/m2/pge-boot/GDebug.cc

## Purpose
Debug.mod provides some simple debugging routines. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `Debug_Halt`, `Debug_DebugString`, `_M2_Debug_init`, `_M2_Debug_fini`. Notable internal helpers include `WriteLn`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef struct Halt__T1_a Halt__T1;`.

## Control Flow
Execution is deliberately simple: formatting helpers stream characters directly to standard output, while the halt path assembles `Module:Function:Line:Message` and terminates through the runtime HALT hook.

## Dependencies
C/C++ dependencies are visible through `stdbool.h`, `string.h`, `limits.h`, `GDebug.h`, `GASCII.h`, `GNumberIO.h`, `GStdIO.h`, `Glibc.h`, `GM2RTS.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/pge-boot/GDebug.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
These routines sit on diagnostic or abort paths; failures tend to hide the original problem or terminate compilation before buffered state is flushed.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `stdbool.h`, `string.h`, `limits.h`, `GDebug.h`, `GASCII.h`, `GNumberIO.h`.
