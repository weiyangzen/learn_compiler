# Research: sources/distcc/src/types.h

## Purpose
Backfills missing socket-related typedefs on older systems so the rest of distcc can compile against a uniform set of names.

## Important APIs/data structures
- Conditionally defines `in_port_t` as `int`.
- Conditionally defines `in_addr_t` as `unsigned long`.

## Control flow
There is no runtime logic. The header is purely a configure-time portability shim guarded by `HAVE_IN_PORT_T` and `HAVE_IN_ADDR_T`.

## Dependencies
Relies on the configure script to set the `HAVE_*` macros accurately.

## Integration points
Included by networking code such as `srvnet.c` and monitor components that want consistent socket types across libc variants.

## Risks
These fallback typedefs are approximations for platforms that lack the standard names. If configure misdetects support, duplicate typedef errors or ABI mismatches are possible.

## Test/build signals
The main signal is that old-platform builds compile cleanly without missing-type errors in networking code.
