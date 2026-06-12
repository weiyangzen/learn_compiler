# Research: sources/ccache/src/ccache/util/exec.cpp

## Purpose
Implements a convenience helper to execute a subprocess and capture combined stdout/stderr as a string.

## Important APIs/data structures
The main API is `util::exec_to_string(const Args&)`. Internal support includes the `CHECK_LIB_CALL` macro and platform-specific subprocess/pipe management code.

## Control flow
`exec_to_string` logs the command, prepares argv pointers, and then branches by platform. On Windows it creates a pipe, launches the child with `CreateProcess`, reads all output from the read end, waits for exit, and errors on non-zero exit code. On POSIX it creates a pipe, sets `posix_spawn` file actions to dup the write end onto stdout/stderr, spawns with inherited environment, drains the read end via `read_fd`, waits with `waitpid`, and similarly errors on non-zero exit status.

## Dependencies
Depends on `Args`, environment and path/logging helpers, file-descriptor utilities, Win32 process APIs, or POSIX `posix_spawn`/`waitpid`.

## Integration points
Useful for any code path that needs synchronous command execution with captured output rather than streaming process management.

## Risks
The helper treats any non-zero exit as failure and returns combined output only on success, so callers needing stderr on failures must rely on the error string alone. Large outputs are buffered fully in memory.

## Test/build signals
Cross-platform branching makes platform coverage important. The use of `Args` and formatted logging shows this helper is intended for controlled internal subprocesses rather than arbitrary shell parsing.
