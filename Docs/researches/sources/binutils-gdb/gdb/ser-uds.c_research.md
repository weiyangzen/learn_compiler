# Research: sources/binutils-gdb/gdb/ser-uds.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-uds.c`
Purpose: Unix-domain socket transport registered under `"local"`.

Important symbols: `uds_open` validates `sun_path` length, creates an `AF_UNIX` stream socket, and connects; `uds_close`, `uds_read_prim`, `uds_write_prim` are straightforward wrappers; `uds_ops` registers the transport.

Dependencies: `serial.h`, `ser-base.h`, `<sys/socket.h>`, `<sys/un.h>`.

Integration role: `serial_open` uses filesystem `stat` to route socket-path names here on non-Windows hosts.

Risks: `strncpy` is safe only because the struct is pre-zeroed and length is bounded first; no async-specialized logic beyond what `ser-base.c` provides.

Study notes: very small transport, useful as the simplest example of a non-device `serial_ops` implementation.
