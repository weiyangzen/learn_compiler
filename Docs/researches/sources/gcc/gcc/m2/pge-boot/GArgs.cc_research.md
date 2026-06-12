# Research: sources/gcc/gcc/m2/pge-boot/GArgs.cc

## Purpose
Args.mod provide access to command line arguments. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `Args_GetArg`, `Args_Narg`, `_M2_Args_init`, `_M2_Args_fini`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef struct Args__T2_a Args__T2;`.

## Control Flow
The file is a thin adapter over the Unix argument vector. `GetArg` bounds-checks the requested index, copies one null-terminated argument into the caller buffer, and `Narg` returns the raw argument count.

## Dependencies
C/C++ dependencies are visible through `stdbool.h`, `GArgs.h`, `GUnixArgs.h`, `GASCII.h`. The closest companion interface/implementation is `sources/gcc/gcc/m2/pge-boot/GArgs.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
The main risk is interface drift: these generated declarations must remain consistent with their Modula-2 sources and any companion bootstrap C/C++ implementation.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no inline tests here; practical validation comes from building the GNU Modula-2 bootstrap toolchain and exercising the compiler passes or runtime wrappers that call into this unit. Build sensitivity is visible through headers such as `stdbool.h`, `GArgs.h`, `GUnixArgs.h`, `GASCII.h`.
