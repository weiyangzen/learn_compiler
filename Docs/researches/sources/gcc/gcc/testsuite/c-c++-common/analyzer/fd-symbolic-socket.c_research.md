# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/fd-symbolic-socket.c

## Purpose
Needed on some targets until we have exception-handling working (PR 111475). In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test_leak_socket`, `test_leak_socket_no_lhs`, `test_close_unchecked_socket`, `test_close_checked_socket`, `test_leak_checked_socket`, `test_bind_on_checked_socket`, `test_bind_on_unchecked_socket`, `test_leak_of_bound_socket`, ...
- Named structs/types in play: `struct sockaddr_un`, `struct sockaddr`
- Externally modeled APIs/calls: `socket`, `close`, `memset`, `strncpy`, `bind`, `listen`

## Control flow
- `test_leak_socket` (lines 15-18): acquires resources via `socket`; expects diagnostics including `leak of file descriptor 'fd'`.
- `test_leak_socket_no_lhs` (lines 20-23): acquires resources via `socket`; expects diagnostics including `leak of file descriptor`.
- `test_close_unchecked_socket` (lines 25-29): acquires resources via `socket`; releases resources via `close`.
- `test_close_checked_socket` (lines 31-37): acquires resources via `socket`; releases resources via `close`; has conditional branches that split analyzer state.
- `test_leak_checked_socket` (lines 39-44): acquires resources via `socket`; has conditional branches that split analyzer state; expects diagnostics including `leak of file descriptor 'fd'`.
- `test_bind_on_checked_socket` (lines 46-57): acquires resources via `socket`; releases resources via `close`; touches I/O-style APIs such as `bind`; has conditional branches that split analyzer state.
- `test_bind_on_unchecked_socket` (lines 59-68): acquires resources via `socket`; releases resources via `close`; touches I/O-style APIs such as `bind`; expects diagnostics including `'bind' on possibly invalid file descriptor 'fd'`.
- `test_leak_of_bound_socket` (lines 70-80): acquires resources via `socket`; touches I/O-style APIs such as `bind`; has conditional branches that split analyzer state; expects diagnostics including `leak of file descriptor 'fd'`.
- `test_listen_without_bind` (lines 82-90): acquires resources via `socket`; releases resources via `close`; has conditional branches that split analyzer state; expects diagnostics including `'listen' on file descriptor 'fd' in wrong phase`.
- `test_listen_on_unchecked_bind` (lines 92-105): acquires resources via `socket`; releases resources via `close`; touches I/O-style APIs such as `bind`; has conditional branches that split analyzer state; expects diagnostics including `'listen' on file descriptor 'fd' in wrong phase`.

## Dependencies
- Headers: `<string.h>`, `<sys/socket.h>`, `<sys/un.h>`, `<unistd.h>`, `<errno.h>`, `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Depends on socket support being available on the target
- Forces `-fno-exceptions`, usually to avoid target-specific EH interactions in analyzer paths

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Hooks directly into GCC analyzer resource/state-machine models for file descriptors or FILE streams

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-require-effective-target sockets }`; `{ dg-additional-options "-fno-exceptions" }`; `{ dg-skip-if "" { hppa*-*-hpux* powerpc*-*-aix* } }`
- Expected warnings: `leak of file descriptor 'fd'`, `leak of file descriptor`, `'bind' on possibly invalid file descriptor 'fd'`, `'listen' on file descriptor 'fd' in wrong phase`
- Path/event notes: `socket created here`, `when 'socket' fails`, `'listen' expects a bound stream socket file descriptor but 'fd' has not yet been bound`, `when 'bind' fails`
