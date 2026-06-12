# Research: sources/gcc/config/ax_lib_socket_nsl.m4

## Purpose
`ax_lib_socket_nsl.m4` discovers whether socket programs on the current platform need `-lsocket`, `-lnsl`, both, or neither.

## Important APIs/data structures
It defines one macro, `AX_LIB_SOCKET_NSL`, plus alias `LIB_SOCKET_NSL`. The macro primarily mutates `LIBS`.

## Control flow
The macro first runs `AC_SEARCH_LIBS(gethostbyname, [nsl])`, then checks whether `socket()` is available without extra libraries. If not, it tries `-lsocket`, and finally a combined `-lsocket -lnsl` case through `AC_CHECK_LIB` with `-lnsl` in the extra-libs argument.

## Dependencies
It depends on Autoconf link tests and the platform C library or networking support libraries.

## Integration points
Configure scripts use the resulting `LIBS` additions before building code that uses BSD sockets or name resolution APIs.

## Risks
This is a narrow link-time probe, so it assumes the chosen symbol placement matches runtime compatibility. The comment explicitly notes that unnecessary `libnsl` linkage can break networking on some systems.

## Test/build signals
Signals are visible in configure link checks and in the final `LIBS` value used by later test compilations or actual networking-related builds.
