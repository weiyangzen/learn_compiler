# Research: sources/distcc/src/exitcode.h

## Purpose
- Centralizes distcc-specific exit codes so client, server, and helper utilities can distinguish infrastructure failures from compiler exit statuses.

## Important APIs/Data Structures
- Defines `enum dcc_exitcode` with values such as `EXIT_DISTCC_FAILED`, `EXIT_CONNECT_FAILED`, `EXIT_TIMEOUT`, `EXIT_BUSY`, and `EXIT_LOCAL_CPP`.
- The numeric range is intentionally high to avoid collision with compiler-return codes.
- Optional `EXIT_GSSAPI_FAILED` is conditionally compiled under `HAVE_GSSAPI`.

## Control Flow
- No executable logic. Control flow impact comes from other files returning or checking these constants to route fallback, retries, or user-visible diagnostics.

## Dependencies
- Self-contained header with no includes.
- The comment explicitly requires synchronization with the distcc man page, so documentation is an external dependency.

## Integration Points
- Included across the listed sources for IO, process, host parsing, and monitoring paths.
- Functions as the shared language for propagating failures through the system.

## Risks
- Any renumbering can silently break scripts, tests, or documentation that treat codes as stable.
- Conditional enum members can create platform-specific behavior differences.

## Test/Build Signals
- Broad inclusion footprint makes this effectively part of distcc’s ABI.
- The embedded warning about manual page duplication is a strong maintenance signal that code and docs must be updated together.
