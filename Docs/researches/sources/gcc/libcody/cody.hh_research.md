# Research: sources/gcc/libcody/cody.hh

## Purpose
This header defines libcody’s public protocol and object model. It declares the message buffer, request and response enums, packet variant, client and server classes, resolver interface, networking helpers, and compile-time platform toggles for the Cody module coordination protocol.

## Important APIs/Data Structures
- Platform/version definitions:
  - `CODY_NETWORKING`
  - `constexpr unsigned Version = 1`
  - `Detail::S2C(...)`
- Transport/data structures:
  - `Detail::MessageBuffer`
  - `Detail::RequestCode`
  - `Detail::FD`
  - `enum class Flags`
  - `class Packet`
- Main public classes:
  - `class Client`
  - `class Resolver`
  - `class Server`
- Optional networking helpers:
  - `OpenSocket`, `ListenSocket`
  - `OpenLocal`, `ListenLocal`
  - `OpenInet6`, `ListenInet6`

## Control Flow
1. Users create a `Client` or `Server` around file descriptors or a direct server pointer.
2. `Client` methods encode protocol requests and return `Packet` responses.
3. `Server` accumulates inbound requests, enters `PROCESSING`, calls virtual `Resolver` methods, then serializes responses.
4. `Resolver` subclasses customize repository lookup, module export/import behavior, include translation, and connection handoff.
5. `MessageBuffer` underlies both directions by providing line-oriented encoding and lexing.

## Dependencies
- Uses standard library containers and strings plus POSIX socket-related types when networking is enabled.
- Implementation is split across `buffer.cc`, `client.cc`, and other libcody source files not in this subset.
- Some behavior depends on `errno`-style status reporting.

## Integration Points
- This is the principal public API surface for libcody consumers.
- `client.cc` implements the client request methods declared here; other source files implement server/resolver/network helpers.
- Build systems or compilers integrating module coordination logic work through these classes and enums.

## Risks
- The header defines a fairly large API surface with move-only variant semantics in `Packet` and manual union management, which raises maintenance complexity.
- Network/file-descriptor portability is conditional and Unix-oriented.
- Protocol evolution is versioned only at a coarse library/protocol level, so adding requests or changing response grammar must be done carefully.

## Test/Build Signals
- Strong build signal: most libcody compilation units include this header.
- Good API-level tests cover packet move semantics, client/server state transitions, resolver overrides, and direct vs FD transport.
- Any public ABI drift here affects all downstream consumers immediately.
