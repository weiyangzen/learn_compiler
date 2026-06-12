# Research: sources/gcc/gcc/cp/mapper-client.h

## Purpose
`mapper-client.h` declares the C++ front end's `module_client` wrapper around the Cody modules-mapper client. The header exposes the minimal construction, state-query, open, and close interfaces needed by the rest of the front end to talk to either an in-process or external modules mapper.

## Important APIs and Data Structures
- `class module_client : public Cody::Client`: the core type exported by the header.
- Private state:
  - `pex_obj *pex`: non-null when the client owns a subprocess launched through `pex`.
  - `sighandler_t sigpipe`: saved SIGPIPE disposition for temporary override during mapper communication.
  - `Cody::Flags flags`: mapper capability flags learned during handshake.
- Constructors:
  - `module_client(Cody::Server *s)`: wraps an in-process Cody server for direct mode.
  - `module_client(pex_obj *pex, int fd_from, int fd_to)`: wraps a subprocess-backed transport.
  - `module_client(int fd_from, int fd_to)`: wraps raw descriptors such as sockets or named pipes.
- `get_flags() const`: exposes the stored Cody capability flags.
- Static lifecycle methods:
  - `open_module_client(...)`
  - `close_module_client(...)`

## Control Flow
- The header itself contains almost no runtime logic; it defines inline constructors and the trivial `get_flags()` accessor.
- Operational control flow is intentionally pushed into `mapper-client.cc`, where the static open/close functions create the appropriate transport/backend and manage process/signal cleanup.
- Construction mode determines later teardown behavior: server-backed instances are "direct" Cody clients, while descriptor- or subprocess-backed instances are indirect transports.

## Dependencies
- `cody.hh`: provides `Cody::Client`, `Cody::Server`, and `Cody::Flags`.
- Platform signal support via `sighandler_t`, with a local fallback typedef when `HAVE_SIGHANDLER_T` is unavailable.
- Forward declarations/types expected from inclusion context: `pex_obj`, `location_t`, and `mkdeps`.

## Integration Points
- The rest of the C++ modules front end includes this header to obtain the mapper client interface without pulling in resolver implementation details.
- `mapper-client.cc` provides the only non-inline behavior promised by this header.
- The inheritance from `Cody::Client` means callers can use generic Cody protocol operations while still retaining GCC-specific lifecycle helpers and flags access.

## Risks
- The header assumes inclusion order or transitive includes provide several supporting types (`pex_obj`, `location_t`, `SIG_IGN`); changing surrounding include structure could break it.
- Because `module_client` inherits directly from `Cody::Client`, ABI or ownership changes in `cody.hh` propagate here immediately.
- The class stores raw pointers and raw signal state rather than RAII wrappers, so correctness depends on `close_module_client()` being used consistently.

## Test/Build Signals
- The header has no direct tests.
- Build health is signaled by successful inclusion/compilation against `cody.hh` and the corresponding implementation in `mapper-client.cc`.
- Constructor/accessor inlining means most mistakes surface as compile/link errors rather than runtime behavior within the header itself.
