# Research: sources/binutils-gdb/gdb/ser-event.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-event.c`
Purpose: implements a selectable event object inside the serial abstraction, using a self-pipe on POSIX and a wrapped Windows event on Win32.

Important symbols: `serial_event_state` stores either `write_fd` or a Windows `HANDLE`; `serial_event_open/close` create and tear down the platform object; `serial_event_wait_handle` exposes the real event handle on Windows; `serial_event_ops` is an internal-only `serial_ops` table; `make_serial_event`, `serial_event_fd`, `serial_event_set`, and `serial_event_clear` are the public API.

Dependencies: `serial.h`, `ser-event.h`, `gdbsupport/filestuff.h`, `gdbsupport/eintr.h`, platform file/event APIs, `serial_open_ops`.

Integration role: lets GDB wake `select`/poll style loops in a race-free way, especially for deferred work from signal handlers or internal wakeups.

Risks: POSIX `serial_event_set` writes a byte without handling full-pipe cases; repeated sets can coalesce or eventually fail silently depending on caller expectations. Windows depends on the serial layer’s special `wait_handle` path because the exposed fd is intentionally dummy-only.

Study notes: the “serial” naming is slightly misleading here; this is an event-loop primitive implemented on top of the serial interface framework.
