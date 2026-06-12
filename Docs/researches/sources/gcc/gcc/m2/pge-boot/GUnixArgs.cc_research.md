# Research: sources/gcc/gcc/m2/pge-boot/GUnixArgs.cc

## Purpose
This file captures process startup arguments and environment pointers so Modula-2 code can access them later. It is a small runtime registration module rather than a parser.

## Important APIs/Data Structures
The public accessors are `UnixArgs_GetArgC`, `UnixArgs_GetArgV`, and `UnixArgs_GetEnvV`. Internal state is held in three static globals: `UnixArgs_ArgC`, `UnixArgs_ArgV`, and `UnixArgs_EnvV`.

## Control Flow
`_M2_UnixArgs_init` records the incoming `argc`, `argv`, and `envp` values into those globals. A static constructor then registers the module with `M2RTS_RegisterModule_Cstr`, so the gm2 runtime can call the init/fini hooks during startup.

## Dependencies
The file includes `config.h` and `m2rts.h`. Its nontrivial integration point is the registration call using the library name constant `m2pim`.

## Integration Points
This module is the bootstrap bridge from C `main`-style process state into gm2 code. Any runtime component that needs argument vectors or the environment can retrieve them through these accessors instead of threading them through every call.

## Risks
The module stores raw pointers from process startup without copying, so consumers rely on the underlying C runtime’s usual lifetime guarantees. It also assumes the registration constructor runs correctly before any gm2 code asks for the values.

## Test/Build Signals
Tests should confirm that registered initialization happens, that accessors return the exact startup values, and that empty or null environment cases behave sensibly. Build linkage depends on `M2RTS_RegisterModule_Cstr` being available with the expected signature.
