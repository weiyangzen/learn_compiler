# Research: sources/bpf-next/fs/gfs2/log.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/log.c`
- Purpose: Core journal/log lifecycle for GFS2: reservation accounting, flush orchestration, AIL management, ordered-data syncing, revoke handling, header writing, shutdown, and the `gfs2_logd` maintenance thread.
- Important symbols/configuration: reservation helpers `gfs2_log_try_reserve`, `gfs2_log_reserve`, `gfs2_log_release`; AIL machinery `gfs2_ail1_flush`, `gfs2_ail1_empty`, `gfs2_ail_drain`; log flush engine `__gfs2_log_flush`, `gfs2_log_flush`; ordered write tracking `gfs2_ordered_write`, `gfs2_ordered_wait`; shutdown path `gfs2_log_shutdown`; thresholds `sd_log_thresh1/2`; minimum flush reservation `GFS2_LOG_FLUSH_MIN_BLOCKS`.
- Dependencies: `lops_before_commit/after_commit` from `lops.h`, metadata I/O and journal bio submission helpers, transaction objects, glock revoke state, writeback APIs, and recovery/header format constants from on-disk headers.
- Integration role: Sits at the center of transaction commit. Transactions reserve blocks here, get converted into on-disk log records via `lops`, and later migrate through AIL1/AIL2 until home-location writeback lets the log tail advance.
- Risks: Correctness relies on delicate accounting between reserved blocks, used blocks, and revoke slots. Withdraw/error handling is intentionally aggressive; once `sd_log_error` or withdrawal occurs, cleanup paths must avoid leaking pinned buffers or transactions. Long retry loops are guarded by 10-minute diagnostics, signaling possible deadlocks or stuck writeback.
- Study notes: The two AIL lists matter: AIL1 means still awaiting in-place writeback; AIL2 means written back but still needed until the tail passes. `__gfs2_log_flush` is the main state machine to trace end-to-end.
