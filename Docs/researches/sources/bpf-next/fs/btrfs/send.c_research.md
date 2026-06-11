# Research: sources/bpf-next/fs/btrfs/send.c

Source group: `group-003543-b6777fbf1739`
Grouped report: `Docs/researches/groups/group-003543-b6777fbf1739_research.md`

## `sources/bpf-next/fs/btrfs/send.c`

Implements the Btrfs `send` ioctl engine: it walks a readonly send root, optionally compares it against a parent root, and emits a versioned send-stream to `send_fd` as TLV-framed commands. The file owns the full pipeline from stream header/subvolume begin through inode/ref/xattr/extent diffing, clone/write decisions, delayed directory renames, utime updates, and final cleanup.

Important symbols and state:
- `struct send_ctx` is the central session object: stream buffer/output state, protocol version/flags, send/parent/clone roots, current inode state, progress cursor, multiple LRU caches, and RB trees for delayed directory move/orphan bookkeeping.
- `struct fs_path` is a small-buffer-optimized path builder with reversible assembly; many helpers (`fs_path_add`, `fs_path_unreverse`, `get_cur_path`) depend on it to materialize “receiver-visible current paths”.
- Stream emission is layered through `begin_cmd()`, `tlv_put*()`, `put_data_header()`, and `send_cmd()`, with CRC32C over the wire-format command.
- Tree walking/diffing is handled by `btrfs_compare_trees()` and `changed_cb()`, which dispatch to `changed_inode`, `changed_ref`, `changed_xattr`, `changed_extent`, and `changed_verity`.
- Extent transmission uses `find_extent_clone()`, `clone_range()`, `send_write_or_clone()`, `send_encoded_extent()`, and `send_hole()`. Protocol/version gates are explicit via `proto_cmd_ok()` and `sctx->proto`.
- Directory rename/delete ordering is encoded in `pending_dir_moves`, `waiting_dir_moves`, `orphan_dirs`, plus helpers like `process_recorded_refs()`, `apply_dir_move()`, and `can_rmdir()`.

Dependencies and integration role:
- Depends heavily on Btrfs internals from `ctree.h`, `backref.h`, `verity.h`, `lru_cache.h`, and inode/root lookup helpers; also uses Linux VFS/page-cache APIs for reading file data and writing to the output file.
- `btrfs_ioctl_send()` is the integration entrypoint: validates permissions/flags, pins send/parent/clone roots, flushes delalloc, ensures commit roots are current, sorts clone roots for `bsearch()`, drives `send_subvol()`, then flushes deferred utimes and emits `BTRFS_SEND_C_END`.
- ABI-facing behavior is controlled by `send.h` enums and buffer-size macros, including v2 encoded/compressed data and v3 fs-verity support.

Risks and tricky areas:
- Correctness depends on subtle “current receiver state” simulation via `send_progress`; path/name cache invalidation is easy to get wrong around orphanization and delayed renames.
- Relocation races are explicitly handled through `last_reloc_trans`, commit-root semaphore checks, backref-cache invalidation, and `restart_after_relocation()`. Missing one of these would yield stale extent pointers or wrong clone sources.
- Clone optimization is constrained by extent ref count, source i_size/alignment, shared-subtree/self-clone rules, and receiver semantics; many cases intentionally fall back to writes.
- Resource accounting is nontrivial: root `send_in_progress` counters, cloned extent buffers, page-cache cleanup, dynamically allocated ref/path structures, and deferred RB-tree cleanup all must stay balanced.
- The code assumes readonly roots and blocks concurrent dedupe/send conflicts; violating those invariants would undermine tree comparison assumptions.

Study notes:
- Read this file in phases: wire format/TLV helpers, path/orphan model, ref processing, extent/clone logic, tree diff engine, then `btrfs_ioctl_send()`.
- The most non-obvious logic is not data copying but directory/ref ordering: `process_recorded_refs()` is the core of incremental send correctness.
- `BTRFS_COMPARE_TREE_SAME` does not always mean “ignore”: same refs can be treated as changed when parent directories changed, and same extents still drive hole tracking.
- Protocol v2/v3 support is additive but not cosmetic: `BTRFS_SEND_A_DATA` encoding, `FALLOCATE`, `FILEATTR`, `ENCODED_WRITE`, and `ENABLE_VERITY` materially change stream generation paths.
