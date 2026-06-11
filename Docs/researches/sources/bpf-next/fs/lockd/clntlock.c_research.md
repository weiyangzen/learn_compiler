# Research: sources/bpf-next/fs/lockd/clntlock.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/clntlock.c`
- Purpose: client-side handling for blocking locks, GRANTED callbacks, and lock reclaim after server reboot.
- Important symbols: global `nlm_blocked` list with `nlm_blocked_lock`; `nlmclnt_init()/done()` bootstrap and teardown lockd/NLM host state; `nlmclnt_prepare_block/queue_block/dequeue_block/wait`; `nlmclnt_grant()` matches callback notifications to blocked requests; `nlmclnt_recovery()` and `reclaimer()` replay granted locks after reboot.
- Dependencies/configuration: depends on `lockd_up/down`, `nlmclnt_lookup_host`, `nlm_bind_host`, `nsm_monitor`-driven recovery state, and kthread infrastructure.
- Integration role: this file provides the long-lived client-side state machine around asynchronous server behavior that `clntproc.c` alone cannot express.
- Risks: blocked-lock matching deliberately ignores cookies and matches on range, pseudopid, peer address, and file handle; reclaim thread restart logic depends on `h_nsmstate`; comment notes “borken server” polling behavior and callback loss.
- Study notes: read together with `clntproc.c` to understand the split between RPC issuance and higher-level waiting/recovery.
