# Research: sources/gcc/gcc/ada/env.c

## Purpose
Provides GNAT’s portable environment-variable layer: get, set, enumerate, unset, and clear environment variables across libc variants that differ sharply in API support and ownership rules.

## Important APIs/Data Structures
- `__gnat_getenv`, `__gnat_setenv`, `__gnat_environ`, `__gnat_unsetenv`, `__gnat_clearenv`.
- Uses raw `char **` environment tables rather than a custom container.
- `xmalloc` maps to `malloc` in runtime-only builds because libiberty is unavailable there.

## Control Flow
- `__gnat_getenv` delegates to `getenv` and returns both pointer and length.
- `__gnat_setenv` prefers `setenv` on Apple and newer/RTP VxWorks; otherwise it synthesizes `name=value` and calls `putenv`.
- `__gnat_environ` selects the correct environment pointer source per platform: `_environ`, `_NSGetEnviron`, global `environ`, or `envGet`.
- `__gnat_unsetenv` either manually compacts the environment table, uses a Windows `putenv("key=")` trick, or calls `unsetenv`.
- `__gnat_clearenv` either nulls the table, iteratively unsets each entry, or calls `clearenv`.

## Dependencies
- Standard headers `stdio.h`, `stdlib.h`, `string.h`.
- Platform-specific VxWorks and Darwin headers.
- Public declarations in `env.h`.

## Integration Points
- Imported by Ada packages needing process-environment manipulation.
- Shares semantics with `env.h`, which is the narrow public header consumed from C.

## Risks
- Manual environment-table editing leaks memory by design on some platforms.
- Ownership rules differ: `putenv` may or may not copy strings, driving platform-specific `free` behavior.
- Returned pointers from `getenv` or `__gnat_environ` can become invalid after later mutation.

## Test/Build Signals
- Portability is the main concern, so test value comes from platform matrix coverage rather than algorithmic unit tests.
- Good runtime checks: set/get/unset/clear cycles, especially on VxWorks, MinGW, Apple shared-library builds, and older Unix targets without `unsetenv`.
