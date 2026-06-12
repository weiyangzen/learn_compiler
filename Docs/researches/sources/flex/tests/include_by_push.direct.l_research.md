# Research: sources/flex/tests/include_by_push.direct.l

## Purpose
This scanner tests nested include handling using flex’s built-in push/pop buffer-state APIs instead of a manual buffer stack. It is a direct comparison point with `include_by_buffer.direct.l`.

## Important APIs / Data Structures
Important interfaces are `testpush_buffer_state`, `testpop_buffer_state`, `yy_create_buffer`, `yy_current_buffer()`, start condition `GET_FILENAME`, and the global `error` flag.

## Control Flow
In `INITIAL`, ordinary text is echoed and an include directive switches to `GET_FILENAME`. A valid filename token is opened as a file, wrapped in a new buffer, and pushed with `testpush_buffer_state(...)`. On `<<EOF>>`, the current file is closed, the buffer state is popped, and scanning terminates only if no current buffer remains.

## Dependencies
The file depends on prefixed non-reentrant flex buffer-stack support plus standard C I/O and `config.h`.

## Integration Points
It runs against the `include_by_push.direct*.txt` fixtures, demonstrating the higher-level buffer-state API that flex exposes for nested include processing.

## Risks
The code assumes pushed buffers and `yyin` remain coherent during unwinding. It still lacks recovery for malformed directives or file-open failures beyond immediate termination.

## Test / Build Signals
The expected signal is the same user-visible include expansion order as the manual-buffer version, but accomplished through push/pop APIs and followed by `TEST RETURNING OK.`.
