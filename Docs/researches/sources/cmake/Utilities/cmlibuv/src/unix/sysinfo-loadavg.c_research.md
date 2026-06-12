# Research: sources/cmake/Utilities/cmlibuv/src/unix/sysinfo-loadavg.c

## Purpose
Implements `uv_loadavg()` using Linux `sysinfo()` for environments where that is the chosen load-average source.

## Important APIs/Data Structures
- Single function `uv_loadavg(double avg[3])`.
- Consumes `struct sysinfo.loads[3]`, converting fixed-point 16.16 values into doubles by dividing by `65536.0`.

## Control Flow
- Calls `sysinfo(&info)`.
- Returns early on failure without touching the array further.
- On success converts the three kernel load slots to floating-point outputs.

## Dependencies
- `<sys/sysinfo.h>` and libuv headers.

## Integration Points
- Supplies the public `uv_loadavg()` API on targets that prefer `sysinfo` rather than `getloadavg` or `sysctl`.
- Often paired with `sysinfo-memory.c`, which uses the same kernel interface family for memory totals.

## Risks
- On failure the function silently returns, so callers must tolerate unchanged output buffers.
- This path is Linux-oriented and depends on the fixed-point semantics of `sysinfo.loads`.

## Test/Build Signals
- Very small implementation and use of `sysinfo` indicate this is a straightforward platform binding.
- Runtime validation is simple: compare output against system tools like `uptime` or `/proc/loadavg`.
- No file-local tests or assertions are present.
