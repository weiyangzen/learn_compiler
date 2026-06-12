# Research: sources/cmake/Utilities/cmlibuv/src/unix/tty.c

## Purpose
Implements the Unix-side libuv TTY adapter: opening a file descriptor as `uv_tty_t`, switching terminal modes, probing terminal size, guessing handle type, and restoring saved terminal settings on close or global reset.

## Important APIs/data structures
- `uv_tty_init(uv_loop_t* loop, uv_tty_t* tty, int fd, int unused)`: validates the descriptor, may reopen a slave TTY to isolate nonblocking changes, initializes the stream handle, and marks readability/writability.
- `uv_tty_set_mode(uv_tty_t* tty, uv_tty_mode_t mode)`: snapshots original `termios`, applies raw or IO mode transforms, and updates `tty->mode`.
- `uv__tty_close(uv_tty_t* handle)` and `uv_tty_reset_mode(void)`: restore saved process-global terminal attributes tracked by `orig_termios_fd` and `orig_termios`.
- `uv_tty_get_winsize(uv_tty_t* tty, int* width, int* height)`: wraps `ioctl(TIOCGWINSZ)`.
- `uv_guess_handle(uv_file file)`: classifies descriptors into `UV_TTY`, `UV_FILE`, `UV_NAMED_PIPE`, `UV_TCP`, `UV_UDP`, or `UV_UNKNOWN_HANDLE`.
- State is coordinated through `orig_termios_fd`, `orig_termios`, and `_Atomic int termios_spinlock`.

## Control flow
`uv_tty_init` first calls `uv_guess_handle`; plain files and unknown handles are rejected. For TTY descriptors it tries to reopen the slave endpoint via `ttyname_r` and `uv__open_cloexec`, then duplicates that fd back so libuv can set nonblocking mode without mutating the shared kernel file state seen by sibling processes. After `uv__stream_init`, it enables nonblocking I/O unless forced into blocking writes, optionally routes through `uv__stream_try_select` on Apple, derives readable/writable flags from the access mode, and opens the stream.

`uv_tty_set_mode` normalizes `RAW_VT` to `RAW`, captures the original `termios` on the first transition away from normal mode, and serializes access with `termios_spinlock` so the global reset path has a consistent snapshot. It then builds a temporary `termios`, mutates flags depending on `UV_TTY_MODE_NORMAL`, `UV_TTY_MODE_RAW`, or `UV_TTY_MODE_IO`, and applies the change through `uv__tcsetattr`.

`uv__tty_close` checks whether the closing fd is the one associated with the global saved terminal state. If so, it restores `orig_termios`, clears `orig_termios_fd`, releases the spinlock, and finally delegates to `uv__stream_close`. `uv_tty_reset_mode` is the async-signal-safe emergency reset path that only succeeds when the spinlock is not already held.

`uv_guess_handle` uses `isatty`, `uv__fstat`, `getsockname`, and `getsockopt(SO_TYPE)` to identify descriptor kind, with platform-specific exceptions for PASE and AIX-like TCP sockets in error states.

## Dependencies
- Public headers: `uv.h`, `internal.h`.
- POSIX/Unix APIs: `fcntl`, `tcgetattr`, `tcsetattr`, `ioctl`, `ttyname_r`, `ptsname`, `getsockname`, `getsockopt`, `fstat`.
- Internal stream/helpers: `uv__stream_init`, `uv__stream_open`, `uv__stream_close`, `uv__stream_fd`, `uv__stream_try_select`, `uv__nonblock`, `uv__open_cloexec`, `uv__dup2_cloexec`, `uv__close`, `uv__fstat`.

## Integration points
- Feeds the generic stream subsystem through `uv__stream_init/open/close`.
- Provides `uv_guess_handle`, which other libuv entry points use to wrap inherited descriptors.
- Shares handle flag definitions from `uv-common.h` through `internal.h`.
- Cooperates with process shutdown or signal recovery via `uv_tty_reset_mode`.

## Risks
- Terminal restoration is process-global but keyed to one fd; the file notes this is imperfect when multiple `uv_tty_t` instances point at the same terminal.
- Reopen logic depends on slave-PTY detection and falls back to blocking writes when isolation fails, which changes I/O behavior.
- `uv_tty_reset_mode` can return `UV_EBUSY` if interrupted during the critical section.
- Handle guessing relies on platform quirks and can misclassify edge cases such as damaged sockets or unusual character devices.

## Test/build signals
- `#if !defined(CMAKE_BOOTSTRAP)` excludes most terminal-mode management in bootstrap builds, so bootstrap configurations exercise a much smaller surface.
- Heavy platform branching for Linux, Apple, NetBSD, PASE, Solaris-family systems, AIX, DragonFly, and MVS indicates behavior must be validated per target OS.
- Assertions around `termios` handling and device classification show the file expects invariant-preserving callers and debug builds to catch misuse.
