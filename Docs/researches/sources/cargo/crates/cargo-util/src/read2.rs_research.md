# Research: sources/cargo/crates/cargo-util/src/read2.rs

## Purpose
Provides a small cross-platform primitive for concurrently draining child stdout and stderr without deadlocking, feeding incremental data to a callback.

## Important APIs/data structures
- Public re-export `read2`.
- Unix implementation: nonblocking `poll` loop over `ChildStdout` and `ChildStderr`.
- Windows implementation: IO completion port plus `miow` overlapped pipe reads with internal `Pipe` state.
- Callback signature: `FnMut(is_stdout, buffer, eof)` lets callers consume and mutate buffered bytes in place.

## Control flow
- Unix:
  - marks both fds nonblocking with `fcntl`.
  - loops on `poll`, reading whichever side became readable.
  - treats `WouldBlock` as transient and EOF as completion.
  - after one stream ends, reuses the remaining fd slot and keeps draining the other side.
- Windows:
  - associates both pipe handles with a completion port.
  - starts overlapped reads on both.
  - on each completion, appends bytes into the destination buffer, reports progress, then schedules the next read until a zero-byte transfer or broken pipe ends the stream.

## Dependencies
- Unix: `libc`.
- Windows: `miow`, `windows_sys`.
- Std I/O and process pipe types.

## Integration points
- `ProcessBuilder::exec_with_streaming` depends on this to interleave stdout/stderr callbacks safely.
- The callback contract supports line-oriented parsing while still allowing the caller to retain trailing partial lines.

## Risks
- Callback consumers must manage partial-buffer state correctly; the helper does not impose message framing.
- Unix implementation uses unsafe libc calls and manual fd state changes.
- Windows path depends on `miow` semantics and raw-handle ownership.

## Test/build signals
- No unit tests in this file.
- Correctness is indirectly exercised by streaming subprocess features elsewhere in Cargo.
