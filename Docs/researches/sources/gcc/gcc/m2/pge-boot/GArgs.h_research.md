# Research: sources/gcc/gcc/m2/pge-boot/GArgs.h

## Purpose
Args.def provide access to command line arguments. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `Args_GetArg`, `Args_Narg`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `stdbool.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/pge-boot/GArgs.cc`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `stdbool.h`.
