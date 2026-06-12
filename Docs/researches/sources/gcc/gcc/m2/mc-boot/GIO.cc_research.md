# Research: sources/gcc/gcc/m2/mc-boot/GIO.cc

## Purpose
`GIO.cc` implements the classic Modula-2 `IO` module on top of `GFIO`. It maps `Read`, `Write`, and `Error` to standard descriptors and adds terminal-mode helpers for raw/buffered I/O and echo control.

## Important APIs/data structures
- Exported calls are `IO_Read`, `IO_Write`, `IO_Error`, `IO_UnBufferedMode`, `IO_BufferedMode`, `IO_EchoOn`, and `IO_EchoOff`.
- The only persistent data structure is `fdState`, an array indexed by descriptors `0..2`, storing `IsEof` and `IsRaw` flags in `IO_BasicFds`.
- Internal helpers `IsDefaultFd`, `doWrite`, `setFlag`, `doraw`, and `dononraw` encapsulate default-descriptor checks and `termios` mutation.

## Control flow
- `_M2_IO_init` initializes `fdState` so stdin/stdout/stderr start in buffered, non-EOF mode.
- `IO_Read` flushes stdout and stderr first, then either performs a direct one-byte `libc_read` loop in raw mode or delegates to `FIO_ReadChar` in buffered mode.
- `IO_Write` and `IO_Error` both funnel through `doWrite`, which writes directly with retry-on-`EAGAIN`/`EINTR` semantics in raw mode and otherwise uses `FIO_WriteChar`.
- `IO_UnBufferedMode` and `IO_BufferedMode` toggle internal raw-mode flags for default descriptors, fetch current terminal attributes, transform them with `doraw` or `dononraw`, and apply them via `termios_tcsetattr`.
- `IO_EchoOn` and `IO_EchoOff` read-modify-write `termios` state using `termios_lecho`.

## Dependencies
- `GFIO` provides the backing buffered standard-stream abstraction.
- `Gtermios` abstracts terminal attribute allocation, querying, and updates.
- `Glibc` and `Gerrno` provide raw `read`/`write` and errno inspection.
- `GASCII` provides the EOF marker used when raw reads fail or hit end-of-stream.

## Integration points
- This file is the main compatibility layer for Modula-2 programs expecting standard `IO` semantics on descriptors `0`, `1`, and `2`.
- It depends on `GFIO` initialization having already installed standard handles and accessible Unix descriptors.
- Terminal-manipulation users reach OS `termios` through this module instead of calling `Gtermios` directly.

## Risks
- Raw-mode bookkeeping only tracks descriptors `0..2`; calling mode toggles on other fds updates the terminal but not `fdState`.
- `IO_Read` treats raw-mode read failures other than `EAGAIN` as EOF and permanently marks stdin EOF in `fdState`, which may be too coarse for transient device errors.
- The direct-write raw path bypasses `GFIO` buffering, so mixed buffered/raw usage on the same stream can surprise callers if ordering is not explicit.
- Several `termios_tcsetattr` results are assigned but not checked, so terminal-mode changes can fail silently.

## Test/build signals
- The module has explicit init/fini hooks and tight coupling to terminal APIs, so integration tests should cover both ordinary buffered console I/O and raw/echo transitions on real or pseudo terminals.
- Raw-mode retry loops and pre-read flushes are concrete behavior points worth preserving in regression tests.
