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

## `sources/bpf-next/fs/btrfs/send.h`

Defines the send-stream wire ABI and the public kernel entrypoint for this subsystem. It is the contract layer between `send.c` and stream consumers/receivers.

Important symbols/configuration:
- `BTRFS_SEND_STREAM_MAGIC` and `BTRFS_SEND_STREAM_VERSION` define stream identity and max protocol version; version 3 is only enabled under `CONFIG_BTRFS_EXPERIMENTAL`, otherwise max is 2.
- `BTRFS_SEND_BUF_SIZE_V1` and `BTRFS_SEND_BUF_SIZE_V2` encode protocol-specific sender buffering assumptions; v2 is sized for headers plus max compressed extent payload.
- Packed wire structs are `btrfs_stream_header`, `btrfs_cmd_header`, and `btrfs_tlv_header`.
- `enum btrfs_send_cmd` assigns stable numeric opcodes, with explicit maxima `BTRFS_SEND_C_MAX_V1/V2/V3`.
- The attribute enum similarly versions the TLV namespace, including the v2 special rule that `BTRFS_SEND_A_DATA` is terminal and lengthless in-command, plus v2 encoded-write fields and v3 verity fields.
- Declares `long btrfs_ioctl_send(struct btrfs_root *send_root, const struct btrfs_ioctl_send_args *arg);`.

Dependencies and integration role:
- Pulls basic kernel type/size/alignment headers and relies on `BTRFS_MAX_COMPRESSED` from surrounding Btrfs headers.
- Consumed by `send.c` to gate protocol features and construct the wire format; also effectively defines what a userspace receiver must parse.

Risks and study notes:
- Enum values and packed struct layout are ABI-sensitive; renumbering or reshaping is incompatible.
- The `BTRFS_SEND_A_DATA` v2 encoding rule is easy to miss and directly affects parser/sender correctness.
- Version cutoffs are central to feature gating: v1 ends at `UPDATE_EXTENT`, v2 adds `FALLOCATE/FILEATTR/ENCODED_WRITE`, v3 adds `ENABLE_VERITY`.
- Because max protocol version is compile-time conditional, code using “latest” must account for kernels built without experimental support.
