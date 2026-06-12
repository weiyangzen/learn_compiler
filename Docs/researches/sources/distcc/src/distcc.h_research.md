# Research: sources/distcc/src/distcc.h

## Purpose
`distcc.h` is the broad internal umbrella header for distcc. It centralizes common attributes/macros, protocol enums, selected type aliases, and a large set of cross-module function declarations used by both the client and daemon.

## Important APIs/Data Structures
- Utility attributes/macros: `NORETURN`, `UNUSED`, `POSSIBLY_UNUSED`, `WARN_UNUSED`, `TRUE`, `FALSE`.
- Protocol enums: `enum dcc_compress`, `enum dcc_cpp_where`, `enum dcc_protover`.
- Constants: `DISTCC_DEFAULT_PORT`, `DISTCC_DEFAULT_STATS_ENABLED`, `DISTCC_DEFAULT_STATS_PORT`.
- Network-storage alias: `dcc_sockaddr_storage`, shaped by `ENABLE_RFC2553`.
- Diagnostic helper macro: `dcc_trace_argv(...)`.
- A wide declaration surface spanning host parsing, SSH/TCP connections, RPC, backoff, argument parsing, temp files, cleanup, cpp handling, file I/O, compression, and many utility helpers.

## Control Flow
The header has no direct runtime behavior beyond the `dcc_trace_argv` macro, which conditionally formats argument vectors only when tracing is enabled.

## Dependencies
It includes system time types and `state.h`, forward-declares `struct dcc_hostdef`, and assumes many consumers will include additional system headers for the declared APIs.

## Integration Points
Almost every source file in this subset includes `distcc.h`. It is the common vocabulary that lets the client CLI, daemon, RPC, compression, argument parsing, and host scheduling code compile against one another.

## Risks
Because it is so broad, changes here can ripple widely. Many declarations rely on implicit prior includes for types like `pid_t`, `size_t`, `sockaddr`, and `off_t`, so include-order fragility is a recurring maintenance risk. The umbrella style also makes dependency boundaries looser than in a more modular design.

## Test/Build Signals
The principal signal is successful whole-subsystem compilation. Since this header defines protocol enums and helper macros, integration tests that traverse client-server workflows are more meaningful than isolated unit tests.
