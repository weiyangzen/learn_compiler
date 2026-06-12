# Research: sources/gcc/libga68/ga68-error.c

## Purpose
This file implements the runtime error-reporting surface for `libga68`, covering fatal generic aborts and specific Algol 68 runtime diagnostics such as bounds failures, NIL dereference, and invalid characters.

## Important APIs/Data Structures
The central API is `_libga68_abort(const char *fmt, ...)`, marked `noreturn` and `printf`-formatted in `ga68.h`. The rest of the file is a family of typed wrappers: `_libga68_assert`, `_libga68_derefnil`, `_libga68_invalidcharerror`, `_libga68_bitsboundserror`, `_libga68_unreachable`, `_libga68_lower_bound`, `_libga68_upper_bound`, `_libga68_bounds`, `_libga68_dim`, and `_libga68_bounds_mismatch`.

## Control Flow
All paths funnel into `_libga68_abort`, which formats to `stderr` via `vfprintf` and then calls `abort()`. Wrapper functions only build consistent `FILE:LINE: runtime error: ...` messages and never return.

## Dependencies
It depends on `ga68.h` for declarations and on the C library for `vfprintf`, `stderr`, and `abort`. Several callers elsewhere in the runtime rely on the exact signatures declared here.

## Integration Points
Allocation, Unicode conversion, and generated Algol 68 code can call these entry points directly. The header exposes them broadly enough that compiler-generated runtime checks can map source locations into consistent diagnostics.

## Risks
The file always terminates with `abort`, not `exit`, so cleanup handlers and buffered output semantics are intentionally bypassed. Message correctness depends on generated callers passing valid file/line metadata and on `%zd` usage matching the platform `ssize_t`/`size_t` model.

## Test/Build Signals
Build success is straightforward C compilation with varargs support. Runtime signals are deterministic abort messages for each wrapper, especially the two-format branch in `_libga68_invalidcharerror` and the dimension/bounds text that generated code is expected to surface unchanged.
