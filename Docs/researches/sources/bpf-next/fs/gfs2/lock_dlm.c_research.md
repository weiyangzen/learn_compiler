# Research: sources/bpf-next/fs/gfs2/lock_dlm.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/lock_dlm.c`
- Purpose: DLM-backed lock manager implementation for GFS2 glocks plus cluster recovery coordination. It translates GFS2 lock states into DLM modes, drives async AST/BAST completion, and manages first-mounter / recovery blocking via special control locks and LVB state.
- Important symbols/configuration: `gdlm_lock`, `gdlm_put_lock`, `gdlm_cancel`; AST callbacks `gdlm_ast` and `gdlm_bast`; stats helpers `gfs2_update_stats`, `gfs2_update_reply_times`, `gfs2_update_request_times`; recovery path `gfs2_control_func`, `control_mount`, `control_first_done`, `gdlm_recover_prep/slot/done`; exported ops table `gfs2_dlm_ops`. Control-lock LVB format uses generation in first 4 bytes plus jid bitmap at `JID_BITMAP_OFFSET`.
- Dependencies: Linux DLM APIs (`dlm_lock`, `dlm_unlock`, `dlm_new_lockspace`, lockspace callbacks), GFS2 glock/stat structures from `incore.h`, workqueue `gfs2_control_wq`, recovery helpers like `gfs2_recover_set`, and trace/error helpers.
- Integration role: This is the bridge between cluster membership/lockspace events and the GFS2 core. Mount/unmount paths call `gdlm_mount`/`gdlm_unmount`; glock operations call `lm_lock`, `lm_put_lock`, `lm_cancel`; DLM recovery callbacks enqueue GFS2 recovery work and unblock glocks when journal recovery is complete.
- Risks: Heavy state coupling through `ls_recover_*` fields, bitflags, and LVB generations makes races subtle. Several error paths use `BUG()`/`BUG_ON()`, so unexpected DLM states are fatal. Blocking semantics depend on correct `GLF_INITIAL`, `GLF_BLOCKING`, and conversion flag handling; mistakes can corrupt lock ordering or mount recovery behavior.
- Study notes: Read this alongside mount/recovery code to understand the first-mounter protocol. The control-lock LVB is the key distributed state machine: generation tracks recovery epochs, jid bits track journals needing replay.
