# Research: sources/bpf-next/fs/nfs/callback_proc.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/callback_proc.c`
- Purpose: implements the semantic handlers for NFSv4 callback operations after XDR decode.
- Important symbols: `nfs4_callback_getattr()`, `nfs4_callback_recall()`, `nfs4_callback_layoutrecall()`, `nfs4_callback_devicenotify()`, `nfs4_callback_sequence()`, `nfs4_callback_recallany()`, `nfs4_callback_recallslot()`, and `nfs4_callback_notify_lock()`.
- Dependencies: delegation management, pNFS layout management, session/slot logic, state-manager scheduling, inode lookup helpers, and tracepoints from `nfs4trace.h`.
- Integration role: this is the policy layer for server-driven state changes: delegation recall, layout recall/device invalidation, backchannel sequencing, and lock notifications.
- Risks: callback sequencing is intentionally single-slot/single-outstanding and rejects cached replies; `nfs4_callback_sequence()` frees decoded referring-call lists on all paths, so callers must not retain them; pNFS recall paths rely heavily on RCU plus superblock active refs and return `DELAY` on transient availability issues.
- Study notes: `pnfs_check_callback_stateid()` enforces RFC5661 ordering rules, including `OLD_STATEID`, `BAD_STATEID`, and `DELAY` behavior when the client sees a suspicious sequence gap without matching referring calls.
