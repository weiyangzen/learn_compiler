# Research: sources/bpf-next/fs/dlm/ast.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/dlm/ast.c`
- Purpose: DLM callback delivery machinery for AST/BAST notifications, including suppression of redundant callbacks and optional delayed/workqueue delivery.
- Important symbols/configuration: `dlm_run_callback()`, `dlm_may_skip_callback()`, `dlm_add_cb()`, and callback workqueue lifecycle `dlm_callback_start/stop/suspend/resume`; flags `DLM_CB_BAST`, `DLM_CB_CAST`; lockspace flags `LSFL_CB_DELAY`, `LSFL_SOFTIRQ`, `LSFL_FS`.
- Dependencies: DLM internal types (`dlm_lkb`, `dlm_rsb`, `dlm_ls`, `dlm_callback`), tracepoints, `lvb_table` compatibility matrix, memory alloc/free helpers, user-mode AST path via `dlm_user_add_ast()`, kernel workqueues/list locking.
- Integration role: centralizes how lock state changes are turned into user/kernel callbacks, either immediately, via softirq-style direct invoke, or queued onto an ordered workqueue.
- Risks: skipping logic depends on historical callback modes/timestamps and can suppress duplicates incorrectly if state tracking is wrong; callback context varies by lockspace flags, so callers must tolerate direct invocation or queued execution; suspend/resume batches delayed callbacks with bounded queue draining (`MAX_CB_QUEUE`).
- Study notes: separate “should we emit?” (`dlm_may_skip_callback`) from “how do we deliver?” (`dlm_add_cb`); compare CAST vs BAST handling and note LVB copy hint logic for user locks.
