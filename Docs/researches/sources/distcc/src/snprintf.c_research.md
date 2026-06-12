# Research: sources/distcc/src/snprintf.c

## Purpose
Provides compatibility implementations of `snprintf()`, `vsnprintf()`, `asprintf()`, `vasprintf()`, and `checked_asprintf()` for systems that lack fully conforming libc variants.

## Important APIs/data structures
- The internal formatter pipeline is `dopr()` plus helpers `fmtstr()`, `fmtint()`, `fmtfp()`, and `dopr_outch()`.
- Parser state macros (`DP_S_*`) and flag macros (`DP_F_*`, `DP_C_*`) encode format scanning behavior.
- `checked_asprintf()` is a distcc convenience wrapper used broadly in this source subset.

## Control flow
When the host system is missing one or more printf-family functions, the file compiles a custom formatter. `dopr()` scans the format string as a state machine, tracks flags/width/precision/modifiers, dispatches to integer/string/floating handlers, and appends bounded output. Compatibility branches also use `VA_COPY` to preserve `va_list` reuse semantics.

## Dependencies
Relies on configure-time `HAVE_*` macros, `va_copy.h`, and standard C headers. The implementation is intentionally self-contained because it replaces libc APIs on older platforms.

## Integration points
Many distcc modules include `snprintf.h` and depend on `checked_asprintf()` or fallback `asprintf()` declarations. This file is infrastructure rather than a protocol or daemon feature.

## Risks
Custom printf implementations are notoriously bug-prone. This one carries a long maintenance history and portability conditionals around floating point, long-long, and C99 semantics. Any subtle divergence from libc behavior can affect logging, path construction, and protocol formatting throughout distcc.

## Test/build signals
The source comments mention a standalone `TEST_SNPRINTF` mode as an embedded build/test signal. In normal builds, successful linking on older libc environments and correct formatted output in logs/path assembly are the practical indicators.
