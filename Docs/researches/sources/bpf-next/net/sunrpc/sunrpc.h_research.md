# Research: sources/bpf-next/net/sunrpc/sunrpc.h

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/sunrpc.h`
- **Purpose:** Small internal SunRPC header for shared private helpers and declarations.
- **Important symbols:** `struct rpc_buffer` (header for dynamically allocated RPC request/reply storage), `sock_is_loopback`, and forward declarations for notifier/auth/service helpers.
- **Integration role:** `struct rpc_buffer` is used by `sched.c`’s `rpc_malloc`/`rpc_free`; `sock_is_loopback` is a generic transport helper.
- **Risk/study notes:** Minimal file, but it marks what the SunRPC core considers internal glue rather than public API.
