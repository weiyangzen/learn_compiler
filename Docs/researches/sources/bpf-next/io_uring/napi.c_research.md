# Research: sources/bpf-next/io_uring/napi.c

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/napi.c`
Implements optional NAPI busy-poll tracking for io_uring waits when `CONFIG_NET_RX_BUSY_POLL` is enabled. Important symbols are registration ops (`io_register_napi`, `io_unregister_napi`, `__io_napi_add_id`), per-context state init/free (`io_napi_init`, `io_napi_free`), and busy-loop execution (`__io_napi_busy_loop`, `io_napi_sqpoll_busy_poll`). It depends on busy-poll networking APIs, RCU-protected per-context lists/hash tables, and `io_should_wake()`/`io_has_work()` from core wait logic. Integration role is reducing socket receive latency by polling NAPI IDs during CQ waits or SQPOLL cycles rather than sleeping immediately. Risks include stale-entry cleanup, RCU/list/hash correctness, mode transitions between static/dynamic tracking, and subtle latency/CPU tradeoffs from busy-poll timeout handling. Study notes: dynamic mode auto-learns socket NAPI IDs; static mode requires explicit registration.
