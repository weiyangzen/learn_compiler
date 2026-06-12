# Research: sources/gcc/gcc/m2/pge-boot/Gerrno.cc

## Purpose
This file exposes the host `errno` value to Modula-2 code. It is a tiny compatibility shim with runtime init and fini hooks.

## Important APIs/Data Structures
The only meaningful export is `errno_geterrno()`, which returns the current `errno`. The `_M2_errno_init` and `_M2_errno_fini` functions are present as empty lifecycle hooks.

## Control Flow
`errno_geterrno` returns immediately with the process-global error number. The init and fini functions are no-ops and contribute only linkable runtime entry points.

## Dependencies
The file includes `config.h`, `system.h`, and `ansidecl.h`, and relies on the host-provided `errno` symbol. It does not depend on other gm2 modules.

## Integration Points
This module provides the bridge for gm2 code that wants to inspect OS or libc error state after wrapper calls such as those in `Glibc.cc`. It is intentionally narrower than exposing the whole strerror family.

## Risks
Because `errno` is thread-local or process-global depending on the platform, callers must read it immediately after the failing operation; this module offers no preservation or translation. The init/fini hooks do not register themselves here, so broader runtime integration must happen elsewhere.

## Test/Build Signals
Tests should induce a known libc failure, then call `errno_geterrno` and compare the result. Build-wise, the file is simple and mainly depends on correct access to the host `errno`.
