# Research: sources/gcc/gcc/config/openbsd-libpthread.h

## Purpose
This header centralizes the OpenBSD library-spec fragment that links `-lpthread` when the user passes `-pthread`, while still linking libc for non-shared links.

## Important APIs/data structures
- Defines `OBSD_LIB_SPEC` as `%{!shared:%{pthread:-lpthread} -lc}`.

## Control flow
There is no runtime control flow. GCC driver spec expansion interprets `OBSD_LIB_SPEC` at link-command construction time:
- For non-shared links, it always includes `-lc`.
- For non-shared links with `-pthread`, it also adds `-lpthread`.

## Dependencies
- This file is macro-only and has no includes. It is expected to be included from higher-level OpenBSD target headers such as `openbsd.h`.

## Integration points
- `openbsd.h` assigns `LIB_SPEC` to `OBSD_LIB_SPEC`, making this definition part of the generic OpenBSD driver behavior.
- Any OpenBSD architecture header that includes `openbsd.h` inherits this pthread-linking rule unless it overrides `LIB_SPEC`.

## Risks
- The spec assumes `-pthread` maps to `-lpthread` on OpenBSD. If the threading library model changes, this macro becomes stale.
- Shared-library links are excluded by design; if some OpenBSD configuration later requires explicit pthread linkage in shared mode, this spec would not supply it.

## Test/build signals
- Build signal is successful driver-spec expansion during GCC target builds.
- Behavioral signal is link command construction for `-pthread` versus non-`-pthread` OpenBSD builds.
