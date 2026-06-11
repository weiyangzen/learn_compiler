# Research: sources/bpf-next/fs/ocfs2/dlm/dlmdebug.c

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmdebug.c`
- Purpose: debug/inspection support for DLM state, both printk-style helpers and `debugfs` views under `CONFIG_DEBUG_FS`.
- Important symbols:
  - `dlm_print_one_lock_resource()` / `__dlm_print_one_lock_resource()` dump lockres ownership, state, refmap, queues, AST reservations, and per-lock details.
  - `dlm_errname()` maps `enum dlm_status` to printable names.
  - `stringify_lockname()` contains OCFS2-specific decoding of some lock names, notably dentry lock formatting.
  - `dump_mle()` and `dlm_print_one_mle()` expose master list entry state, node maps, refs, and event/use flags.
  - `debug_*_open/read/release` plus seq/debugfs plumbing expose `dlm_state`, `locking_state`, `mle_state`, and `purge_list`.
- Dependencies/configuration:
  - Uses `debugfs`, `seq_file`, page allocations, bitmap helpers, and OCFS2 cluster constants like `O2NM_MAX_NODES`.
  - `CONFIG_DEBUG_FS` gates most runtime file interfaces; the printk helpers and `dlm_errname()` remain available regardless.
- Integration role: operational introspection layer for diagnosing queueing, ownership, recovery, purge, and migration problems in live kernels.
- Risks:
  - Debug output takes spinlocks and walks internal queues; safe for diagnostics, but noisy or expensive in pathological states.
  - `dlm_print_one_mle()` allocates and formats but does not emit the buffer directly in the visible code; it appears intended for side effects through `dump_mle()` population, so its utility should be checked in broader context.
  - Debugfs snapshots are one-page buffers and may truncate large state dumps.
- Study notes: `locking_state` format is structured (`NAME:`, `LRES:`, `LOCK:` lines), which is useful if any tooling parses it.
