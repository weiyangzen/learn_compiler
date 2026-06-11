# Research: sources/bpf-next/fs/dlm/lock.c

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/lock.c`
- Purpose: main DLM engine. It implements local/user lock APIs, resource discovery/creation, queueing/grant rules, remote messaging, reply handling, recovery of in-flight operations, and purge/rebuild logic.
- Important symbols: stage split is explicit in the file header: `dlm_lock/unlock` -> `request|convert|unlock|cancel_lock` -> `_request|...` -> `do_request|...`; rsb lifecycle centers on `find_rsb*()`, `deactivate_rsb()`, `dlm_rsb_scan()`; lock queues are managed by `add_lkb()/del_lkb()/grant_lock()/revert_lock()/remove_lock()`.
- Locking semantics: `__dlm_compat_matrix` and `dlm_lvb_operations` encode grant compatibility and LVB transfer rules; `_can_be_granted()` plus `can_be_granted()` enforce VMS-style queue ordering, `QUECVT`, `EXPEDITE`, conversion-deadlock handling, and alternate modes (`ALTPR`, `ALTCW`).
- Messaging/integration: remote operations serialize to `struct dlm_message` via `create_message()/send_args()/send_common()` and are rehydrated in `receive_*()` handlers. Directory integration flows through `set_master()`, `send_lookup()`, `receive_lookup[_reply]()`, and `dlm_master_lookup()`.
- Recovery role: waiter recovery (`dlm_recover_waiters_pre/post()`), dead-node lock purge (`dlm_recover_purge()`), post-recovery granting (`dlm_recover_grant()`), and master/process copy reconstruction (`dlm_recover_master_copy()`, `dlm_recover_process_copy()`) all live here.
- User-space path: `dlm_user_*()` wraps the same core engine with `struct dlm_user_args`, per-process lock tracking, orphan adoption/purge, and fake AST/BAST placeholders.
- Debug hooks: `dlm_debug_add_lkb()` and `dlm_debug_add_lkb_to_waiters()` intentionally let debugfs synthesize locks/waiters directly into live structures.
- Risks: this file mixes many state machines at once: rsb active/inactive transitions, local vs master vs process copy lkbs, overlapping unlock/cancel, async grant/BAST delivery, and recovery-time fake replies. The hardest invariants are around waiter refcounts/list membership and the dual master fields (`res_nodeid`/`res_master_nodeid`).
- Study notes: trace the normal remote-request path first (`request_lock` -> `set_master` -> `send_request` -> `receive_request` -> `send_request_reply` -> `receive_request_reply`). Then study `find_rsb_dir()` and `deactivate_rsb()` to understand why inactive rsbs remain hashed.
