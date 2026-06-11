# Research: sources/binutils-gdb/gdb/ser-base.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-base.c`
Purpose: generic shared implementation for serial transports: buffered reads, async event-loop integration, error-stream draining, and default no-op tty/line-control operations.

Important symbols: `reschedule` is the core async state machine around `FD_SCHEDULED`, `NOTHING_SCHEDULED`, and timer IDs; `fd_event` fills the input FIFO via `ops->read_prim`; `push_event` repeatedly nags clients until buffered input is drained; `generic_readchar` centralizes FIFO/sticky-error handling; `do_ser_base_readchar` does synchronous waiting via `interruptible_select`; `ser_base_read_error_fd` forwards side-channel stderr to `gdb_stderr`; `ser_base_async` toggles event handlers.

Dependencies: GDB event loop (`add_file_handler`, `create_timer`, `delete_timer`), `serial.h`, `event-top.h`, host `select`/time APIs, `deprecated_ui_loop_hook`, transport-specific `serial_ops` low-level methods.

Integration role: most serial backends delegate their high-level read/write/async behavior here and only provide OS- or transport-specific primitives like `read_prim`, `write_prim`, and availability probes.

Risks: async behavior depends on careful `bufcnt` semantics, with negative values used as sticky EOF/error codes; the error-fd path assumes nonblocking or an `avail` callback; comments note some dead/legacy timeout behavior and dependence on deprecated UI hooks.

Study notes: this is the backbone of GDB’s serial abstraction. Understand `bufcnt`, `bufp`, and `async_state` first; backend files mostly plug into this machinery.
