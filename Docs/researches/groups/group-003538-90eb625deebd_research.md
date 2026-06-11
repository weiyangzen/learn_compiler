## `sources/bpf-next/fs/btrfs/ioctl.c`
- Purpose: main Btrfs ioctl implementation and dispatcher. It translates userspace ABI structs into internal operations for inode flags, subvolumes/snapshots, device management, scrub/balance/quota, tree search, encoded I/O, send, fs label/features, and shutdown.
- Important symbols/configuration: `btrfs_ioctl()`, `btrfs_compat_ioctl()`, many `BTRFS_IOC_*` handlers, 32-bit compat structs under `CONFIG_64BIT`/`CONFIG_COMPAT`, and io_uring entrypoint `btrfs_uring_cmd()`. `btrfs_fileattr_get/set()` bridge VFS fileattr APIs to Btrfs inode flags.
- Dependencies: heavily coupled to nearly every Btrfs subsystem visible in includes: transactions, roots, qgroups, scrub, send, compression, block groups, uuid tree, defrag, file I/O, fsverity, and locking. It also depends on VFS permission/write-intent helpers (`mnt_want_write_file`, `inode_owner_or_capable`, `capable`).
- Integration role: this is the userspace control plane for Btrfs. Many handlers reserve transactions/metadata, acquire `subvol_sem` or exclusive-op state, mutate persistent root/inode metadata, and coordinate with async kernel paths like ordered extents, relocation, scrub, and io_uring task work.
- Risks: ABI handling is dense and error-prone, especially compat packing and partial-copy semantics. Many operations have subtle concurrency/state gates (`subvol_sem`, `snapshot_lock`, exclusive ops, running send, zoned/extent-tree-v2 feature exclusions). Encoded read/write paths intentionally return with locks held in async cases and rely on follow-up cleanup; that path is correctness-sensitive.
- Study notes: break this file into clusters rather than reading linearly: flag/fileattr handling, subvolume lifecycle, device lifecycle, search/lookup ioctls, maintenance ops, feature/label ops, encoded ioctl/io_uring I/O, then the final dispatcher table.

## `sources/bpf-next/fs/btrfs/ioctl.h`
- Purpose: public internal header for ioctl-related entrypoints shared across Btrfs sources.
- Important symbols: declarations for `btrfs_ioctl`, `btrfs_compat_ioctl`, `btrfs_fileattr_get/set`, `btrfs_ioctl_get_supported_features`, `btrfs_sync_inode_flags_to_i_flags`, `btrfs_update_ioctl_balance_args`, `btrfs_uring_cmd`, and `btrfs_uring_read_extent_endio`.
- Dependencies: forward-declares `struct file`, `dentry`, `mnt_idmap`, `file_kattr`, `io_uring_cmd`, `btrfs_inode`, `btrfs_fs_info`, and `btrfs_ioctl_balance_args`.
- Integration role: exposes the ioctl dispatch surface plus a few helpers needed outside `ioctl.c`, notably fileattr sync, balance status export, and io_uring encoded-I/O completion plumbing.
- Risks: small header, but it defines the callable boundary for code that assumes ioctl-side locking and ABI semantics; mismatched declarations would be high impact.
- Study notes: useful as the compact index of which `ioctl.c` helpers are intended to be reused elsewhere versus kept file-local.

## `sources/bpf-next/fs/btrfs/locking.c`
- Purpose: implements tree-lock wrappers, root-node lock acquisition loops, lockdep class assignment/reset, and the custom DREW lock primitive.
- Important symbols/configuration: `btrfs_tree_{read_,}lock[_nested]`, `btrfs_try_tree_read_lock`, `btrfs_unlock_up_safe`, `btrfs_{read_,try_}lock_root_node`, `btrfs_set_buffer_lockdep_class`, `btrfs_maybe_reset_lockdep_class`, and `btrfs_drew_*`. Lockdep keysets are compiled only with `CONFIG_DEBUG_LOCK_ALLOC`; owner tracking is only active with `CONFIG_BTRFS_DEBUG`.
- Dependencies: uses `extent_buffer->lock`, root/node accessors from `ctree.h`, tracepoints, waitqueues, and atomic counters. DREW lock users are external; this file only provides the primitive.
- Integration role: standardizes how Btrfs tree nodes are locked and how lockdep interprets nested tree operations. The DREW lock provides the A-B exclusion used by snapshot-related paths in `ioctl.c`.
- Risks: lock ordering assumptions are encoded in subclasses and comments rather than enforced by type system. The DREW lock intentionally favors readers; misuse could starve writers or hide race assumptions. `btrfs_lock_root_node()` loops until `root->node` stabilizes, so callers rely on reference/lifetime rules being correct.
- Study notes: the lockdep keyset table is important context for interpreting lockdep reports; the DREW comments explain the unusual semantics better than the code itself.

## `sources/bpf-next/fs/btrfs/locking.h`
- Purpose: declarations and lock-related macros for tree locks, lockdep annotations, and DREW locks.
- Important symbols: `enum btrfs_lock_nesting`, `enum btrfs_lockdep_trans_states`, lockdep helper macros (`btrfs_might_wait_for_event`, `btrfs_lockdep_acquire/release`, inode/state variants), `btrfs_tree_unlock_rw`, `struct btrfs_drew_lock`, and the lock function prototypes. `static_assert(BTRFS_NESTING_MAX <= MAX_LOCKDEP_SUBCLASSES)` guards subclass budget.
- Dependencies: ties Btrfs internals to kernel lockdep APIs, waitqueues, atomics, and `extent_io.h`.
- Integration role: central contract for lock nesting classes and for annotating non-lock wait-event dependencies so lockdep can reason about them. `ioctl.c`’s io_uring encoded I/O path uses the inode lockdep acquire/release helpers declared here.
- Risks: macro-heavy API means misuse is easy and review-dependent. The distinction between write/read/event/state lockdep maps is semantic rather than type-checked.
- Study notes: read this before interpreting any Btrfs lockdep annotation; it explains why some waits are modeled as rwsem acquisition.

## `sources/bpf-next/fs/btrfs/lru_cache.c`
- Purpose: generic small LRU cache built from a maple tree plus per-key linked lists to handle key collisions or multi-generation entries.
- Important symbols: `btrfs_lru_cache_init`, `btrfs_lru_cache_lookup`, `btrfs_lru_cache_store`, `btrfs_lru_cache_remove`, `btrfs_lru_cache_clear`, and local helper `match_entry`.
- Dependencies: uses `maple_tree`, `list_head`, `kfree`, and `ASSERT` from `messages.h`.
- Integration role: reusable Btrfs utility for caches keyed by `u64`, with optional `gen` disambiguation. The implementation supports 32-bit maple-tree key-width limitations by storing collisions in linked lists.
- Risks: ownership is strict: entries must be kmalloc-allocated and embedded at offset 0 as documented in the header, because removal frees the entry directly. No locking is provided, so callers must serialize access. Eviction occurs before incrementing `size`, which is subtle but intentional.
- Study notes: good example of a kernel container utility that handles 32-bit vs 64-bit key-width issues without changing caller-visible key type.

## `sources/bpf-next/fs/btrfs/lru_cache.h`
- Purpose: type definitions and API for the generic Btrfs LRU cache helper.
- Important symbols: `struct btrfs_lru_cache_entry`, `struct btrfs_lru_cache`, iteration macro `btrfs_lru_cache_for_each_entry_safe`, helper `btrfs_lru_cache_lru_entry()`, and function prototypes.
- Dependencies: `maple_tree`, `list_head`, `types.h`.
- Integration role: documents the storage contract for cache users, especially that `key` is full `u64` while the maple tree may only index lower bits on 32-bit systems.
- Risks: header comment constraints are operationally important: first-member embedding and kmalloc allocation are assumed by `.c`. Violating them is memory-corruption territory.
- Study notes: the note about same-low-32-bit keys on 32-bit systems is the key design rationale for the secondary linked-list structure.

## `sources/bpf-next/fs/btrfs/lzo.c`
- Purpose: implements Btrfs-specific LZO workspace management and the on-disk/in-bio LZO compression format for compressed extents.
- Important symbols: `lzo_alloc_workspace`, `lzo_free_workspace`, `lzo_compress_bio`, `lzo_decompress_bio`, `lzo_decompress`, helper routines for folio/bio packing, and exported compression-level descriptor `btrfs_lzo_compress`. The format uses a global header plus per-segment headers, each `LZO_LEN` bytes.
- Dependencies: kernel LZO library, folio/bio helpers, Btrfs compression helpers (`btrfs_alloc_compr_folio`, `btrfs_decompress_buf2page`, etc.), inode/fs metadata, and logging via `btrfs_err`.
- Integration role: converts between page-cache/file data and Btrfs compressed extent layout, including multi-segment regular extents and single-segment inline extents. It feeds/writebacks compressed bios and reconstructs data on read.
- Risks: format handling is boundary-sensitive: segment headers must not cross sector boundaries, zero padding is significant, and size validation protects against corrupt extents. Error paths must carefully free only unqueued folios. Compression aborts early with `-E2BIG` if output expansion exceeds acceptable bounds.
- Study notes: the large block comment at top is the authoritative visible format description; the rest of the file closely implements that format with folio-sized buffering.

## `sources/bpf-next/fs/btrfs/messages.c`
- Purpose: Btrfs logging/error-reporting implementation, including fs-state stringification, error decoding, forced-readonly handling, ratelimited printk wrappers, 32-bit limit warnings, and fatal panic reporting.
- Important symbols: `btrfs_decode_error`, `__btrfs_handle_fs_error`, `_btrfs_printk`, `__btrfs_panic`, and on 32-bit builds `btrfs_warn_32bit_limit` / `btrfs_err_32bit_limit`. `fs_state_chars` maps `fs_info->fs_state` bits to single-character suffixes.
- Dependencies: `fs_info`, superblock state, discard stop, mount options (`PANIC_ON_FATAL_ERROR`), and standard printk/ratelimit infrastructure.
- Integration role: centralizes how Btrfs surfaces operational state and transitions into readonly-after-fatal-error behavior. Many other files rely on the macros in `messages.h`, which funnel into functions here.
- Risks: `__btrfs_handle_fs_error()` both logs and mutates filesystem state by forcing readonly once mounted; callers must use it only for fatal paths. Error reporting under mount vs post-mount differs. The per-loglevel ratelimiting means flooding lower priorities will not suppress higher ones.
- Study notes: useful for interpreting log format fields like `state ...` suffixes and why later operations often return `-EROFS` after an earlier hidden failure.

## `sources/bpf-next/fs/btrfs/messages.h`
- Purpose: logging, assertion, and fatal-error macro layer for Btrfs.
- Important symbols: `btrfs_{crit,err,warn,info}`, ratelimited variants, `btrfs_debug`, `ASSERT`, `DEBUG_WARN`, `btrfs_handle_fs_error`, and `btrfs_panic`. Also defines 32-bit limit constants and prototypes.
- Dependencies: printk, bug macros, optional `CONFIG_PRINTK`, `CONFIG_DYNAMIC_DEBUG`, `DEBUG`, `CONFIG_BTRFS_ASSERT`, and `CONFIG_BTRFS_DEBUG`.
- Integration role: provides the ubiquitous diagnostics API used across the shown files. `ASSERT` is richer than a plain `BUG_ON`, supporting optional formatted context.
- Risks: there appears to be a visible typo in the `DEBUG` branch: `LOGLEVEl_DEBUG` instead of `LOGLEVEL_DEBUG` in `btrfs_debug_rl`, which would matter only in that specific compile configuration. Assertion macros intentionally BUG on failure, so they are not lightweight checks.
- Study notes: understanding the compile-time branches here helps explain why some logs disappear in non-PRINTK or non-DEBUG builds.

## `sources/bpf-next/fs/btrfs/misc.h`
- Purpose: assorted small utilities and convenience macros used across Btrfs.
- Important symbols: cleanup-pointer macros `AUTO_KFREE` / `AUTO_KVFREE`, `ENUM_BIT`, bio iteration helpers (`bio_iter_phys`, `btrfs_bio_for_each_block*`, `bio_get_size`, `init_bvec_iter_for_bio`), conditional wakeups, percentage/power-of-two helpers, simple bytenr RB-tree helpers, and bitmap range tests.
- Dependencies: generic kernel memory, bio, rbtree, bitmap, waitqueue, and math helpers.
- Integration role: shared low-level utilities. In the provided subset, `AUTO_KFREE` is used in `ioctl.c`, `bio_get_size` is used in `lzo.c`, and `cond_wake_up*` are used in ordered-extent completion paths.
- Risks: utilities are thin wrappers, so misuse propagates directly. `bio_get_size()` is explicitly only for non-cloned bios. The simple RB helpers assume structs begin with `struct rb_simple_node`.
- Study notes: this header is mostly “glue”; focus on the helpers that recur in the code under study rather than trying to memorize everything.

## `sources/bpf-next/fs/btrfs/ordered-data.c`
- Purpose: manages ordered extents, which track in-flight file writes until I/O completion and metadata finalization.
- Important symbols: ordered-tree search/insert helpers, `btrfs_alloc_ordered_extent`, `btrfs_add_ordered_sum`, `btrfs_finish_ordered_extent`, `btrfs_mark_ordered_io_finished`, `btrfs_wait_ordered_range`, lookup helpers, `btrfs_wait_ordered_extents/roots`, range lock-and-flush helpers, `btrfs_split_ordered_extent`, and init/exit for `btrfs_ordered_extent_cache`.
- Dependencies: inode/root/fs structures, qgroup accounting, extent I/O locking, workqueues, delayed iput, writeback/filemap, logging, and transaction pending-order tracking.
- Integration role: this is the bridge between data I/O completion and persistent metadata updates. It maintains per-inode RB trees and per-root/global lists, queues finish work, coordinates fsync/writeback ordering, and releases qgroup/delalloc resources at the right time.
- Risks: concurrency is dense: multiple locks (`ordered_tree_lock`, root/global ordered lists, transaction state), reference counting, and waitqueue signaling must stay consistent. Split logic forbids compressed extents and partially completed extents. Error handling is subtle because writeback errors must still allow ordered extent completion before new writes/fdatasync paths proceed.
- Study notes: model each ordered extent as a lifecycle object: allocate -> insert -> decrement `bytes_left` on I/O completion -> queue finish work -> remove from trees/lists -> final put. The comments around fast fsync interaction are especially important.

## `sources/bpf-next/fs/btrfs/ordered-data.h`
- Purpose: ordered-extent type definitions, flags, and API declarations.
- Important symbols: `struct btrfs_ordered_sum`, `enum` flag bits for `btrfs_ordered_extent::flags`, masks `BTRFS_ORDERED_EXCLUSIVE_FLAGS` and `BTRFS_ORDERED_TYPE_FLAGS`, `struct btrfs_ordered_extent`, `struct btrfs_file_extent`, and the public ordered-data function prototypes.
- Dependencies: list/rbtree/refcount/completion/waitqueue infrastructure plus `async-thread.h`.
- Integration role: defines the state machine payload used by ordered write tracking. The flag documentation is especially important because many correctness assertions in `.c` depend on mutually exclusive type bits.
- Risks: fields like `num_bytes`, `ram_bytes`, `disk_num_bytes`, `offset`, and `bytes_left` have different meanings across regular, compressed, NOCOW, PREALLOC, and ENCODED cases; callers must populate them consistently.
- Study notes: read the flag comments first; they encode the key invariants used throughout `ordered-data.c`.

## `sources/bpf-next/fs/btrfs/orphan.c`
- Purpose: tiny helper implementation for inserting and deleting orphan items in a Btrfs tree.
- Important symbols: `btrfs_insert_orphan_item` and `btrfs_del_orphan_item`.
- Dependencies: transaction handle, root, key types (`BTRFS_ORPHAN_OBJECTID`, `BTRFS_ORPHAN_ITEM_KEY`), path allocation, tree search/insert/delete helpers.
- Integration role: encapsulates the specific tree-key format for orphan tracking so callers do not open-code it.
- Risks: very small surface, but correctness depends on using the exact key tuple and on caller transaction context. Delete returns `-ENOENT` if item not found.
- Study notes: this file is straightforward; the main thing to retain is the orphan key shape and that both helpers allocate their own `btrfs_path`.

## `sources/bpf-next/fs/btrfs/orphan.h`
- Purpose: declarations for orphan item helpers.
- Important symbols: prototypes for `btrfs_insert_orphan_item` and `btrfs_del_orphan_item`.
- Dependencies: forward declarations of `btrfs_trans_handle` and `btrfs_root`.
- Integration role: narrow API boundary for orphan tree manipulation.
- Risks: none visible beyond the transactional expectations inherited from the `.c`.
- Study notes: this header is only an interface marker; the meaningful behavior is entirely in `orphan.c`.
