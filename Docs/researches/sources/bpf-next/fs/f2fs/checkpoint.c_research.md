# Research: sources/bpf-next/fs/f2fs/checkpoint.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/f2fs/checkpoint.c`
- Purpose: major checkpointing, metadata I/O, dirty-inode/orphan tracking, and checkpoint-thread orchestration for F2FS.
- Important symbols: meta-folio helpers `f2fs_grab_meta_folio()`, `f2fs_get_meta_folio()`, `f2fs_ra_meta_pages()`; block validation `f2fs_is_valid_blkaddr()`; checkpoint loading `validate_checkpoint()` and `f2fs_get_valid_checkpoint()`; checkpoint write path `block_operations()` -> `do_checkpoint()` -> `f2fs_write_checkpoint()`.
- Locking/instrumentation: wrapper functions `f2fs_down_*_trace()` / `f2fs_up_*_trace()` combine rwsem locking with elapsed-time tracing and temporary priority uplift. The file actively measures long checkpoint/lock stalls.
- State management: maintains dirty inode/orphan/radix-tree tracking via `__add_ino_entry()`, `f2fs_add_orphan_inode()`, `f2fs_release_ino_entry()`, and related helpers; manages checkpoint flags in `update_ckpt_flags()`.
- Integration role: central coordination point for NAT/SIT flushing, summary writing, orphan recovery, quota flushing, merged write submission, device-cache flush, and checkpoint request coalescing via `f2fs_issue_checkpoint()` and the dedicated checkpoint kthread.
- Risks: correctness depends on ordering across many locks (`cp_rwsem`, `cp_global_sem`, `node_change`, `node_write`, quota semaphores) and on exact persistence sequencing. Error handling often escalates to `SBI_NEED_FSCK`, `f2fs_handle_error()`, or checkpoint stop, so malformed metadata or I/O failures are high impact.
- Study notes: separate read-side boot recovery (`f2fs_get_valid_checkpoint()`, orphan recovery) from write-side checkpoint creation. The comments around `block_operations()` and `do_checkpoint()` are especially helpful for understanding the consistency protocol.
