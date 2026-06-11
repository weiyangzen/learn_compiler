# Research: sources/binutils-gdb/gdb/serial.h

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/serial.h`
Purpose: main public interface and data model for GDB’s serial subsystem.

Important symbols: `enum serial_rc` negative return codes; `struct serial` instance state including FIFO buffer, `error_fd`, async callback, and refcount; `struct serial_ops` backend vtable with optional Win32 wait-handle hooks; public APIs for open/close/read/write/raw/tty/parity/async/debug/pipe creation.

Dependencies: Win32 headers under `USE_WIN32API`; many implementations across `serial.c`, `ser-base.c`, and backend files.

Integration role: this is the stable seam between generic remote/protocol code and host/transport-specific implementations.

Risks: interface mixes exception-throwing methods (`serial_write`, some open/setbaudrate paths) with negative-status APIs (`serial_readchar`, flushes), so callers must know which model applies; `struct serial` exposes many fields used internally by helpers, making invariants cross-file and subtle.

Study notes: the comments are high value. `bufcnt` semantics and `async` hooks are especially important.
