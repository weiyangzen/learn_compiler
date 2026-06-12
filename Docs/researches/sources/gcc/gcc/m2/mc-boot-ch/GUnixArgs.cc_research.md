# Research: sources/gcc/gcc/m2/mc-boot-ch/GUnixArgs.cc

## Purpose
Captures process startup arguments and environment pointers in static globals so Modula-2 code can query them later.

## Important APIs/Data Structures
Defines three static globals: `UnixArgs_ArgC`, `UnixArgs_ArgV`, and `UnixArgs_EnvV`. Exports getters `UnixArgs_GetArgC`, `UnixArgs_GetArgV`, `UnixArgs_GetEnvV`, plus lifecycle hooks `_M2_UnixArgs_init`, `_M2_UnixArgs_fini`, and `_M2_UnixArgs_dep`.

## Control Flow
Initialization stores `argc`, `argv`, and `envp` into the static globals. Later getters simply return the stored values. Finalization and dependency hooks are empty.

## Dependencies
Depends on startup code calling `_M2_UnixArgs_init` before any getter is used. It includes `config.h` but otherwise relies only on standard C pointer semantics and C linkage.

## Integration Points
This file is part of the mc boot/runtime scaffold that exposes Unix-style process arguments to the Modula-2 side without copying them. Other modules can import these getters instead of threading startup state manually.

## Risks
The stored pointers alias the process-provided arrays directly, so lifetime and mutability follow platform conventions rather than explicit ownership. If getters run before initialization, the file offers no guard against uninitialized data.

## Test/Build Signals
Build signal is successful linkage of the exported C symbols. Runtime validation should confirm that argument count, argument vector contents, and environment pointer visibility match the process start state.
