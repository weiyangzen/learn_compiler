# Research: sources/bpf-next/net/core/stream.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/stream.c`
- Purpose: generic helpers for stream-style sockets, mainly waiting/wakeup behavior for connect, close, and memory pressure.
- Important symbols: `sk_stream_write_space`, `sk_stream_wait_connect`, `sk_stream_wait_close`, `sk_stream_wait_memory`, `sk_stream_error`, `sk_stream_kill_queues`.
- Dependencies: generic socket waitqueues and flags from `net/sock.h`, TCP state constants, signal handling, and socket error/shutdown state.
- Integration role: shared by TCP-like protocols to avoid duplicating standard stream send/receive blocking semantics.
- Risks: timeout and wakeup logic is subtle; `SOCK_NOSPACE` and `SOCKWQ_ASYNC_NOSPACE` bits must be set/cleared consistently or poll/write wakeups can be lost.
- Study notes: compare `sk_stream_wait_memory()` with `sock_wait_for_wmem()` in `sock.c`; both wait for send-buffer relief but target different protocol assumptions.
