# Research: sources/bpf-next/fs/smb/server/oplock.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/oplock.c`
- Purpose: implements oplock and lease lifecycle management: grant, break, downgrade, lookup, notification dispatch, durable-handle lease checks, and global lease-table bookkeeping.
- Important symbols: `alloc_opinfo`, `opinfo_get/opinfo_put`, `smb_grant_oplock`, `oplock_break`, `smb_break_all_*`, `parse_lease_state`, `smb2_find_context_vals`, `lookup_lease_in_table`, and durable/create-context response builders (`create_lease_buf`, `create_durable_*`, `create_posix_rsp_buf`).
- Dependencies: deep coupling to `ksmbd_file`, `ksmbd_inode`, `ksmbd_work`, `ksmbd_conn`, SMB2 create/oplock protocol structs, share/session management, and global server workqueue/async response infrastructure.
- Integration role: this is the core coherence layer between SMB caching semantics and Linux file opens. It mediates file-open concurrency, sends SMB2 oplock/lease break notifications, and populates create response contexts.
- Risks: concurrency is the main hazard. The code mixes RCU, spinlocks, rwsems, wait queues, and atomics; correctness depends on publication order (`o_fp` before list insertion), reference counts, and pending-break bits. Lease semantics depend on exact SMB state transitions and can easily regress interop or durable reconnect behavior.
- Study notes: follow `smb_grant_oplock()` first, then `oplock_break()`, then lease-table helpers. The comments around publication ordering are especially important for understanding races fixed in this code.
