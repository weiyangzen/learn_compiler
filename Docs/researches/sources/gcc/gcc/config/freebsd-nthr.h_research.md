# Research: sources/gcc/gcc/config/freebsd-nthr.h

## Purpose
Marks a FreeBSD configuration as having no thread support by defining `FBSD_NO_THREADS`.

## Important APIs/Data Structures
- `FBSD_NO_THREADS` is the single configuration macro.

## Control Flow
No runtime logic exists here. Other FreeBSD config headers test this macro to alter `LIB_SPEC` behavior and reject `-pthread`.

## Dependencies
- Intended to pair with `freebsd-spec.h`, which conditionally changes link behavior based on `FBSD_NO_THREADS`.

## Integration Points
- Included by thread-disabled FreeBSD target variants.
- Influences driver diagnostics and default library selection rather than backend code generation.

## Risks
- Small but user-visible: if included in the wrong target configuration, `-pthread` handling becomes incorrect.

## Test/Build Signals
- Validation comes from driver/link tests confirming `-pthread` is rejected with the documented error when threads are disabled.
