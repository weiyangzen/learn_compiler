# Research: sources/bpf-next/fs/gfs2/recovery.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/recovery.c`
- Purpose: Journal replay and recovery execution, including log-header validation, descriptor iteration, revoke tracking, statfs recovery, and coordination callbacks back into the lock manager.
- Important symbols/configuration: replay helpers `gfs2_replay_read_block`, `gfs2_revoke_add/check/clean`; log-header parsing `__get_log_header`, `get_log_header`; descriptor walker `foreach_descriptor`; journal cleanup `clean_journal`; worker `gfs2_recover_func`; queue helper `gfs2_recover_journal`; pointer init `gfs2_log_pointers_init`.
- Dependencies: metadata I/O, log/replay operation dispatch from `lops.h`, quota/statfs structures in headers, glock/journal descriptors, recovery workqueue `gfs2_recovery_wq`, and lock-manager callback `lm_recovery_result`.
- Integration role: Runs journal replay when first mounting or recovering failed nodes. It scans descriptors twice, uses `lops` to rebuild metadata/jdata and revoke state, updates statfs side data, writes a clean unmount-style header, and notifies DLM recovery control of success or give-up.
- Risks: Replay correctness depends on matching on-disk descriptor formats exactly and honoring revoke ordering with wraparound logic. Recovery refuses replay on read-only or frozen states in some cases, which changes cluster behavior. Errors often escalate to withdrawal or failed recovery notifications.
- Study notes: The two-pass scan is central: first collect revoke information, then replay non-revoked blocks. `gfs2_recover_func` is the best single entrypoint for understanding end-to-end recovery flow.
