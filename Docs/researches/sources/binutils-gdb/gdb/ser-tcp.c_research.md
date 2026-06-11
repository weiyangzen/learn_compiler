# Research: sources/binutils-gdb/gdb/ser-tcp.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-tcp.c`
Purpose: TCP serial transport for Unix-like systems, plus shared socket helpers used on Windows.

Important symbols: configurable `tcp_auto_retry` and `tcp_retry_limit`; `wait_for_connect` polls connection progress while keeping the UI responsive; `try_connect` performs nonblocking connect + `getsockopt(SO_ERROR)` completion; `net_open/net_close/net_read_prim/net_write_prim` are the shared socket transport core; `ser_tcp_send_break` sends Telnet IAC BREAK; Unix-only `tcp_ops` registers the `"tcp"` backend; `INIT_GDB_FILE` adds `set/show tcp auto-retry` and `connect-timeout`.

Dependencies: `ser-base.h`, `ser-tcp.h`, connection-spec parsing, socket APIs, `interruptible_select`, CLI set/show framework, platform-specific error handling.

Integration role: provides remote TCP transport for GDB’s serial abstraction and shared primitives for the MinGW backend.

Risks: retry behavior is stateful and depends on polling cadence; connect logic treats `ECONNREFUSED` specially; socket setup flips nonblocking on for connect then back off, so future changes must preserve that sequence.

Study notes: this file is a good example of transport code that separates platform-independent connect policy from backend registration.
