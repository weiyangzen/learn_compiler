# Research: sources/gcc/gcc/m2/pge-boot/GIO.cc

## Purpose
`GIO.cc` implements simple character-oriented I/O on top of `GFIO`, with optional raw terminal mode and echo control for file descriptors. It is the bridge between the higher-level `FIO` file abstraction and termios-style terminal configuration for standard descriptors.

## Important APIs/Data Structures
- Public entry points are `IO_Read`, `IO_Write`, `IO_Error`, `IO_UnBufferedMode`, `IO_BufferedMode`, `IO_EchoOn`, and `IO_EchoOff`.
- Private structures:
  - `IO_BasicFds` contains `IsEof` and `IsRaw` flags for one descriptor.
  - `fdState` is a fixed array covering descriptor ids `0..2` (`MaxDefaultFd`).
- Internal helpers:
  - `IsDefaultFd` restricts special state tracking to stdin/stdout/stderr.
  - `doWrite` chooses direct raw writes or buffered `FIO_WriteChar`.
  - `setFlag`, `doraw`, and `dononraw` manipulate termios flags.
  - `Init` resets `fdState`.

## Control Flow
- `_M2_IO_init` calls `Init`, which clears EOF/raw flags for the three standard descriptors.
- `IO_Read` first flushes `FIO_StdOut` and `FIO_StdErr`, then branches on raw mode for descriptor `0`:
  - in raw mode it loops on direct `libc_read`, treating non-`EAGAIN` failures as EOF and returning `ASCII_eof`;
  - in buffered mode it delegates to `FIO_ReadChar(FIO_StdIn)`.
- `IO_Write` and `IO_Error` delegate to `doWrite` for stdout and stderr respectively.
- `doWrite` branches on raw mode for the target default descriptor:
  - raw mode writes directly to the Unix fd obtained from `FIO_GetUnixFileDescriptor`, retrying on `EAGAIN` and `EINTR`;
  - buffered mode delegates to `FIO_WriteChar`.
- `IO_UnBufferedMode` and `IO_BufferedMode` toggle `fdState[fd].IsRaw` for default descriptors, fetch current termios state, mutate many flags through `doraw`/`dononraw`, and commit the new mode with `tcsetattr`.
- `IO_EchoOn` and `IO_EchoOff` only toggle the terminal echo flag, again via termios get/set calls.

## Dependencies
- Direct includes are `GStrLib.h`, `GSYSTEM.h`, `Glibc.h`, `GFIO.h`, `Gerrno.h`, `GASCII.h`, and `Gtermios.h`.
- Higher-level data movement and standard handle ownership come from `GFIO`.
- Raw-mode system calls depend on `libc_read`, `libc_write`, and errno helpers such as `errno_geterrno`, `errno_EAGAIN`, and `errno_EINTR`.
- Terminal configuration depends on the `termios_*` wrapper API rather than direct libc `termios` structs.

## Integration Points
- `GIO.h` is the public contract for this implementation.
- The module is tightly coupled to `GFIO`: it relies on `FIO_StdIn`, `FIO_StdOut`, `FIO_StdErr`, flushing, character I/O, and retrieval of underlying Unix fds.
- Because the raw-mode bookkeeping is only maintained for descriptors `0`, `1`, and `2`, this module is specifically an integration layer for process standard streams rather than a general fd wrapper.

## Risks
- Raw-mode state is tracked only in `fdState` for descriptors `0..2`; toggling termios on other descriptors still attempts terminal changes but does not record raw-mode state locally.
- `dononraw` re-enables many flags broadly rather than restoring a previously captured termios snapshot, so transitions are not lossless relative to the original terminal configuration.
- `IO_Read` treats some read failures as EOF and returns `ASCII_eof`, which collapses distinct failure causes into one sentinel.
- Direct write loops in raw mode stop only on success or a non-retry error; if the descriptor repeatedly returns retryable errors, the loop can spin.

## Test/Build Signals
- The file is generated from `IO.mod`, so edits are generator-sensitive.
- `_M2_IO_init` / `_M2_IO_fini` confirm this is another runtime module with explicit initialization hooks.
- The dependence on `GFIO` and `Gtermios` means build verification needs both buffered runtime I/O and terminal wrapper layers to link successfully.
