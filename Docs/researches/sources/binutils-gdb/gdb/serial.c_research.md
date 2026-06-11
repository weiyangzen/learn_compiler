# Research: sources/binutils-gdb/gdb/serial.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/serial.c`
Purpose: central implementation of GDB’s serial abstraction: backend registry, open/close/refcounting, logging/debugging, synchronous API wrappers, async toggling, and CLI configuration.

Important symbols: `serial_ops_list` backend registry; `serial_open` selects `"pipe"`, `"tcp"`, `"local"`, or `"hardwire"` based on name syntax and socket `stat`; `new_serial` initializes `struct serial`; `serial_readchar` and `serial_write` wrap backend calls with logging/debug traces; `serial_async` manages callback registration and mode changes; `serial_pipe` builds a paired serial pipe; `INIT_GDB_FILE` registers `set/show serial baud`, `parity`, `remotelogfile`, `remotelogbase`, and debug controls.

Dependencies: `serial.h`, CLI helpers, backend registration via `serial_add_interface`, UI file/logging helpers, Windows wait-handle helpers under `USE_WIN32API`.

Integration role: every transport backend plugs into this layer through `serial_ops`. Higher-level remote protocols talk to `struct serial` rather than OS-specific APIs.

Risks: backend selection is syntax-based and intentionally simple; global logging state is single-instance (`serial_logfp`), so concurrent serial sessions share it; close path must carefully coordinate async teardown, linked-list removal, and refcount release.

Study notes: this file defines the contract backends must satisfy. Read `struct serial` and `struct serial_ops` in `serial.h` immediately after this.
