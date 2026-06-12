# Research: sources/gcc/gcc/m2/gm2-libs/sckt.def

## Purpose
Declares a minimal TCP socket abstraction for Modula-2 code, exposing server/client setup and basic peer/local metadata access.

## Important APIs/Data Structures
Defines opaque handle types `tcpServerState` and `tcpClientState` as `ADDRESS`. The exported API covers server establishment and accept (`tcpServerEstablish*`, `tcpServerAccept`), socket/peer inspection, client socket creation by hostname or IP, and connect-time finalization through `tcpClientConnect`.

## Control Flow
The intended lifecycle is explicit in the signatures: create a server state, accept a client, query server/client metadata; or create a client state, connect, then query the resulting socket/endpoint. The file itself contains only declarations.

## Dependencies
Depends on an implementation module that wraps BSD/POSIX sockets and on `SYSTEM.ADDRESS` for opaque state passing.

## Integration Points
Acts as a low-level networking contract for Modula-2 libraries that need TCP connectivity without exposing C socket structures directly.

## Risks
Opaque `ADDRESS` handles hide ownership and lifetime rules, so misuse can leak resources or dereference invalid state. The interface is intentionally narrow and TCP-specific, which limits portability to non-socket or IPv6-oriented use cases unless the implementation broadens behind the same handle shape.

## Test/Build Signals
Build success requires matching socket wrapper symbols at link time. Runtime validation should cover server bind/listen/accept, client connect by name and numeric IP, and correctness of the reported port/IP accessors.
