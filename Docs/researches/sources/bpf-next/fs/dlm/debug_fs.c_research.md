# Research: sources/bpf-next/fs/dlm/debug_fs.c

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/debug_fs.c`
- Purpose: exposes DLM internal state through `debugfs`, mainly resource/lock table dumps (`format1`..`format4`), waiter inspection/mutation, and per-node midcomms diagnostics.
- Important symbols: `print_format{1,2,3,4}*()` render different views of `dlm_rsb`/`dlm_lkb`; `table_seq_*()` iterates either `ls_slow_active` or `ls_slow_inactive`; `waiters_read/write()` inspects and injects waiter state; `dlm_rawmsg_write()` sends raw midcomms payloads if size is between `sizeof(struct dlm_header)` and `PAGE_SIZE`.
- Configuration/surfaces: root dirs are `debugfs_create_dir("dlm", NULL)` and `"comms"` beneath it; per-lockspace files include `<ls>`, `<ls>_locks`, `<ls>_all`, `<ls>_toss`, `<ls>_waiters`; per-node comms files include `state`, `flags`, `send_queue_count`, `version`, `rawmsg`.
- Dependencies: uses `struct dlm_ls/dlm_rsb/dlm_lkb` from `dlm_internal.h`, recovery helpers from `lock.c`, and midcomms accessors from `midcomms.h`; relies on `seq_file`, `debugfs`, and kernel locking (`mutex`, spinlocks, `read_lock_bh`).
- Integration role: this is the operator/debug entrypoint for live lockspace state, including inactive toss-list resources and synthetic test injection via `dlm_debug_add_lkb*`.
- Risks: `table_write2()` parses `lkb_flags` then `lkb_nodeid`, but calls `dlm_debug_add_lkb(ls, ..., lkb_flags, lkb_nodeid, ...)` while the callee signature is `(nodeid, dflags, status)` in `lock.c`/`lock.h`; that appears to swap nodeid and flags for injected debug locks.
- Study notes: format 3 is the densest forensic dump; format 4 is specifically for inactive/tossed rsbs; `debug_buf` is global and serialized with `debug_buf_lock`, so waiter dumps are intentionally single-reader.
