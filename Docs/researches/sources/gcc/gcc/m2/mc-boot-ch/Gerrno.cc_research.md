# Research: sources/gcc/gcc/m2/mc-boot-ch/Gerrno.cc
## Purpose
This file is a minimal adapter that exposes libc `errno` to Modula-2 code.

## Important APIs/Data Structures
The only substantive API is `errno_geterrno(void)`, which returns the current thread-local `errno` value. `_M2_errno_init` and `_M2_errno_fini` are empty module hooks. There are no custom data structures.

## Control Flow
Control flow is trivial: `errno_geterrno` immediately returns `errno`; the lifecycle hooks do nothing.

## Dependencies
It includes `config.h`, `system.h`, and `ansidecl.h`, and relies on the host C runtime definition of `errno`.

## Integration Points
This is meant to be linked into GNU Modula-2 runtime code that needs to inspect host error status after wrapper calls in files such as `Glibc.c`, `Gwrapc.c`, `network.c`, or `Gtermios.cc`.

## Risks
The wrapper only exposes reading `errno`; it does not snapshot, reset, or translate it. Callers must read it immediately after the failing operation if they want meaningful results.

## Test/Build Signals
The file is intentionally tiny and uses `extern "C"` plus `_M2_*` hooks, which are strong signals that it is a runtime glue layer. There are no embedded tests.
