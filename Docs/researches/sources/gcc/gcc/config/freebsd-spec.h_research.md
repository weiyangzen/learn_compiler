# Research: sources/gcc/gcc/config/freebsd-spec.h

## Purpose
Provides common FreeBSD driver spec fragments shared across FreeBSD targets, especially target predefines, CRT selection, libc/pthread link behavior, and dynamic-linker path selection.

## Important APIs/Data Structures
- `FBSD_TARGET_OS_CPP_BUILTINS()` defines `__FreeBSD__`, `unix`, `__KPRINTF_ATTRIBUTE__`, and system assertions.
- `FBSD_CPP_SPEC`, `FBSD_STARTFILE_SPEC`, `FBSD_ENDFILE_SPEC`.
- `FBSD_LIB_SPEC` plus supporting fragments `FBSD_LINK_PG_*` and `FBSD_LINK_PG_NOTE`.
- `FBSD_DYNAMIC_LINKER`.
- `FBSD_TARGET_CPU_CPP_BUILTINS()` is a no-op extension point for per-CPU overlays.

## Control Flow
This file is declarative. GCC driver flow uses it to:
1. Add FreeBSD preprocessor builtins.
2. Choose startup/end files based on `-shared`, `-pie`, and profiling.
3. Select link libraries and `-pthread` behavior based on `FBSD_MAJOR` and `FBSD_NO_THREADS`.

## Dependencies
- Requires `FBSD_MAJOR` from surrounding target config.
- Is included by `freebsd.h` and some non-FreeBSD powerpc configurations, so it intentionally limits itself to `FBSD_*` names.

## Integration Points
- Serves as the reusable policy layer beneath `freebsd.h`.
- Affects frontend builtin environment and driver-stage link command generation.

## Risks
- Dense spec strings and version-conditioned library policy are easy to regress.
- The file explicitly supports reuse outside pure FreeBSD targets, so unprefixed additions would be hazardous.
- Dynamic linker path and profiling-library assumptions can drift with OS releases.

## Test/Build Signals
- Strong signals are `-dumpspecs` review and link tests for `-shared`, `-pie`, `-pthread`, `-pg`, and thread-disabled variants across major-version splits.
