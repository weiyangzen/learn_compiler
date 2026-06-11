## `sources/bpf-next/fs/jffs2/compr.c`
- Purpose: central JFFS2 compression manager. Maintains the global compressor registry, chooses compression mode per write, dispatches decompression on read, and initializes/exits compiled-in compressor backends.
- Important symbols/config: `jffs2_compressor_list`, `jffs2_compressor_list_lock`, global `jffs2_compression_mode`, `jffs2_is_best_compression()`, `jffs2_selected_compress()`, public `jffs2_compress()`/`jffs2_decompress()`, registration APIs, and init ordering in `jffs2_compressors_init()`.
- Dependencies: `struct jffs2_compressor` from `compr.h`; mount override fields from `jffs2_sb_info.mount_opts`; backend init/exit hooks (`jffs2_zlib_init`, `jffs2_lzo_init`, etc.); Linux list/spinlock/slab APIs.
- Integration role: every data-node write path that wants compression funnels through `jffs2_compress()`, while read paths use `jffs2_decompress()` based on on-flash `comprtype`.
- Risks: global compressor list and per-compressor `usecount` make this subsystem highly stateful; size-selection mode reallocates per-compressor scratch buffers under lock/unlock windows; “best compression” selection only accepts outputs smaller than input; fallback path aliases `*cpage_out` to original input and relies on callers to free via `jffs2_free_comprbuf()`.
- Study notes: compression policy is either global or mount-overridden; “priority” uses first enabled compressor in list order, while “size” and “favourlzo” iterate all compressors and steal the winning backend’s scratch buffer.

## `sources/bpf-next/fs/jffs2/compr.h`
- Purpose: compression subsystem interface and constants.
- Important symbols/config: compressor priorities (`JFFS2_*_PRIORITY`), compression modes (`JFFS2_COMPR_MODE_*`), `FAVOUR_LZO_PERCENT`, and `struct jffs2_compressor` fields for callbacks, disable flag, scratch buffer, and stats.
- Dependencies: core JFFS2 types (`jffs2_fs_i.h`, `jffs2_fs_sb.h`, `nodelist.h`), kernel memory/list/type headers, and Kconfig gates like `CONFIG_JFFS2_ZLIB`, `CONFIG_JFFS2_LZO`.
- Integration role: defines the ABI between the manager in `compr.c` and individual codec backends.
- Risks: `struct jffs2_compressor` stores mutable runtime state directly in the backend descriptor, so lifetime and synchronization matter; disabled macros for Rubin codecs are compile-time policy knobs, not runtime options.
- Study notes: absent backends compile to inline no-op init/exit stubs, so `jffs2_compressors_init()` can call them unconditionally.

## `sources/bpf-next/fs/jffs2/compr_lzo.c`
- Purpose: LZO codec backend for JFFS2.
- Important symbols/config: global workspaces `lzo_mem` and `lzo_compress_buf`, `deflate_mutex`, `alloc_workspace()`, `jffs2_lzo_compress()`, `jffs2_lzo_decompress()`, and registered descriptor `jffs2_lzo_comp`.
- Dependencies: kernel LZO API (`lzo1x_1_compress`, `lzo1x_decompress_safe`), `vmalloc/vfree`, and the compressor registration API from `compr.h`.
- Integration role: provides a high-priority fast codec; can be selected directly (`FORCELZO`) or favored by policy mode.
- Risks: single global workspace serializes all LZO compression calls; compression copies through a shared temp buffer before writing to caller output; init failure must free both workspaces.
- Study notes: scratch size is `lzo1x_worst_compress(PAGE_SIZE)`, so this backend is tuned around page-sized writes rather than arbitrary large chunks.

## `sources/bpf-next/fs/jffs2/compr_rtime.c`
- Purpose: implements the simple RTIME byte-oriented LZ77-ish compressor/decompressor.
- Important symbols/config: stack `positions[256]` tables, `jffs2_rtime_compress()`, `jffs2_rtime_decompress()`, and descriptor `jffs2_rtime_comp`.
- Dependencies: only basic kernel/JFFS2 headers and the compression registration API.
- Integration role: lightweight alternative codec with low complexity and no global workspace.
- Risks: decompressor trusts source stream shape and only bounds-checks output growth; compressor only emits useful output if every `(literal, runlen)` pair beats raw input; no explicit source-length guard in decompressor loop beyond `destlen`.
- Study notes: algorithm tracks the last position per byte value and encodes one literal plus one repetition count, so it is simple but specialized.

## `sources/bpf-next/fs/jffs2/compr_rubin.c`
- Purpose: Rubin arithmetic-coding-based codecs, including dynamic Rubin and legacy Rubin-MIPS decompression support.
- Important symbols/config: arithmetic state structs `pushpull` and `rubin_state`, bit probability tables (`bits_mips`, `BIT_DIVIDER_MIPS`), low-level `encode()/decode()`, shared `rubin_do_compress()/rubin_do_decompress()`, and registered descriptors for `rubinmips` and `dynrubin`.
- Dependencies: JFFS2 compressor framework plus raw kernel/JFFS2 headers.
- Integration role: mainly backward-compatibility and optional compression support; both backends are compile-time disabled for compression by macros in `compr.h`.
- Risks: compressor ID mapping is visually surprising: `jffs2_rubinmips_comp.compr = JFFS2_COMPR_DYNRUBIN` and `jffs2_dynrubin_comp.compr = JFFS2_COMPR_RUBINMIPS`; `jffs2_rubinmips_comp` has `compress = NULL`, so it is decompression-only here; arithmetic coder has dense state transitions and limited inline validation.
- Study notes: `dynrubin` prepends 8 per-bit probability bytes to the stream; `rubinmips` uses fixed probabilities; the code deliberately keeps an old `rubinmips` compressor path disabled with `#if 0`.

## `sources/bpf-next/fs/jffs2/compr_zlib.c`
- Purpose: zlib codec backend for JFFS2.
- Important symbols/config: `STREAM_END_SPACE`, global `deflate_mutex`/`inflate_mutex`, shared `z_stream` objects `def_strm`/`inf_strm`, workspace alloc/free helpers, and registered descriptor `jffs2_zlib_comp`.
- Dependencies: kernel zlib APIs, workspace sizing helpers, `vmalloc`, and the compressor framework.
- Integration role: default high-compression backend; init allocates long-lived inflate/deflate workspaces and compression uses zlib level 3.
- Risks: shared global streams serialize all zlib activity; compressor assumes `STREAM_END_SPACE` is enough for flush/finalization; decompressor logs inflate errors but still returns `0`, so visible error signaling is weak.
- Study notes: decompression can skip the Adler32 trailer by using negative `wbits` when the zlib header permits it, trading checksum verification for speed.

## `sources/bpf-next/fs/jffs2/debug.c`
- Purpose: debug-only integrity checks and dump helpers for block accounting, fragtrees, node refs, raw nodes, and prewrite flash verification.
- Important symbols/config: sanity checks `__jffs2_dbg_acct_sanity_check*`, paranoia checks for fragtrees/accounting/prewrite, dump helpers for block lists/node refs/fragtree/buffers/nodes, and many `BUG()` paths.
- Dependencies: `debug.h` feature macros, CRC32 helpers, `jffs2_flash_read()`, MTD state in `jffs2_sb_info`, and fragtree/node-ref utilities from `nodelist.h`.
- Integration role: support code for diagnosing corruption or violated invariants during mount, GC, erase, and write paths.
- Risks: many checks hard-stop with `BUG()`; dump code is large and lock-sensitive; prewrite check reads back target flash range and can be expensive.
- Study notes: this file encodes many filesystem invariants worth learning first, especially accounting equations and fragtree assumptions around `REF_PRISTINE`.

## `sources/bpf-next/fs/jffs2/debug.h`
- Purpose: debug configuration header and macro façade for diagnostics, dumps, and integrity checks.
- Important symbols/config: `CONFIG_JFFS2_FS_DEBUG` levels, per-subsystem debug-enable macros, `jffs2_dbg(level, ...)`, severity wrappers (`JFFS2_ERROR`, `JFFS2_WARNING`, etc.), and wrapper macros that compile checks/dumps in or out.
- Dependencies: kernel logging, current task PID reporting, and declarations implemented in `debug.c`.
- Integration role: all other JFFS2 files include this indirectly via `nodelist.h` and use the macros without paying cost when debug is disabled.
- Risks: the `jffs2_dbg_dump_buffer` macro expands to `__jffs2_dbg_dump_buffer(*buf, len, offs)`, which looks type-incorrect and suspicious in the enabled-debug path; many wrappers are statement-like macros with semicolon quirks.
- Study notes: “sanity” checks are always enabled in this header, while more expensive paranoia/dump paths depend on debug level.

## `sources/bpf-next/fs/jffs2/dir.c`
- Purpose: directory inode/file operations implementation: lookup, readdir, create/link/unlink, symlink, mkdir/rmdir, mknod, and rename.
- Important symbols/config: exported `jffs2_dir_operations` and `jffs2_dir_inode_operations`; helpers `jffs2_lookup()`, `jffs2_readdir()`, `jffs2_create()`, `jffs2_symlink()`, `jffs2_mkdir()`, `jffs2_rename()`.
- Dependencies: VFS inode/dentry APIs, CRC32 for raw node headers, core JFFS2 write helpers (`jffs2_do_create`, `jffs2_write_dnode`, `jffs2_write_dirent`, `jffs2_do_unlink`, `jffs2_do_link`), and per-inode mutex `f->sem`.
- Integration role: bridges Linux VFS directory semantics to JFFS2’s append-only dirent/inode-node model.
- Risks: multi-step operations often write inode metadata first and dirent second, so failures can leave cleanup paths to reconcile partial state; rename is explicitly non-atomic and documents hard-link fallback on unlink failure; directory entry lookup depends on sorted `dents` and version selection.
- Study notes: symlink/mkdir/mknod all follow a similar two-phase pattern: reserve/write inode node, then reserve/write dirent node, then splice into in-memory lists.

## `sources/bpf-next/fs/jffs2/erase.c`
- Purpose: erase-block lifecycle management: submit erases, verify erased blocks, write clean markers, recycle or quarantine bad blocks, and free node refs for erased blocks.
- Important symbols/config: `jffs2_erase_pending_blocks()`, `jffs2_erase_block()`, `jffs2_erase_succeeded()`, `jffs2_erase_failed()`, `jffs2_mark_erased_block()`, `jffs2_block_check_erase()`, and `jffs2_free_jeb_node_refs()`.
- Dependencies: MTD erase/read/point APIs, block/accounting lists in `jffs2_sb_info`, cleanmarker helpers, and raw-node-ref structures from `nodelist.h`.
- Integration role: consumes fully dirty GC output and returns verified free blocks to allocation, or moves failing media to bad-block handling.
- Risks: heavy lock choreography across `erase_free_sem` and `erase_completion_lock`; error paths refile blocks between multiple lists and must keep accounting exact; `jffs2_remove_node_refs_from_ino_list()` walks mixed raw-ref/inode-cache terminal structures and is subtle.
- Study notes: cleanmarker handling diverges for OOB-vs-inline storage; erase verification prefers `mtd_point()` full-block reads and falls back to paged reads.

## `sources/bpf-next/fs/jffs2/file.c`
- Purpose: regular-file VFS operations, address-space operations, page/folio read path, and writeback into JFFS2 inode nodes.
- Important symbols/config: exported `jffs2_file_operations`, `jffs2_file_inode_operations`, `jffs2_file_address_operations`; key helpers `jffs2_fsync()`, `jffs2_do_readpage_nolock()`, `jffs2_write_begin()`, `jffs2_write_end()`.
- Dependencies: folio/pagecache APIs, `jffs2_read_inode_range()`, `jffs2_write_inode_range()`, reservation helpers, and per-inode/per-superblock locks.
- Integration role: turns page-cache reads/writes into append-only flash nodes and hole nodes as needed.
- Risks: write path depends on strict lock ordering between folio locks, `f->sem`, and `c->alloc_sem`; `write_begin` may emit a zero-compression hole node when writing past EOF; `write_end` writes padded/aligned ranges and may clear uptodate on partial persistence.
- Study notes: JFFS2 writes whole pages opportunistically when ending exactly at page boundary to reduce node count; `fsync` explicitly triggers GC-assisted write-buffer flush for the inode.

## `sources/bpf-next/fs/jffs2/fs.c`
- Purpose: superblock/inode core: setattr, statfs, inode eviction/iget/new_inode, remount handling, mount setup/teardown helpers, and flash-type setup dispatch.
- Important symbols/config: `jffs2_do_setattr()`, `jffs2_setattr()`, `jffs2_statfs()`, `jffs2_iget()`, `jffs2_new_inode()`, `jffs2_do_fill_super()`, `jffs2_gc_fetch_inode()/release_inode()`, `jffs2_flash_setup()/cleanup()`.
- Dependencies: VFS inode/superblock APIs, ACL/security helpers, mount-time `fs_context`, MTD device type checks, mount/build helpers (`jffs2_do_mount_fs`, `jffs2_sum_exit`, flash-specific setup functions).
- Integration role: this is the main glue from Linux superblock/inode lifecycle into JFFS2’s on-flash node format and in-core caches.
- Risks: setattr for symlinks rereads and rewrites the entire metadata payload; mount flow has a long failure-unwind chain; `jffs2_gc_fetch_inode()` relies on inocache state transitions and mixed `iget/ilookup` behavior to avoid races with deletion.
- Study notes: `jffs2_do_fill_super()` enforces minimum erase-block count, aligns flash size down to erase size, allocates the inocache hash, mounts the medium, then materializes inode 1 as root.

## `sources/bpf-next/fs/jffs2/gc.c`
- Purpose: garbage collector core. Selects victim blocks, validates unchecked inodes before GC, moves live nodes, rewrites metadata/dirents/data/hole nodes, and hands empty blocks to erase.
- Important symbols/config: `jffs2_find_gc_block()`, `jffs2_garbage_collect_pass()`, `jffs2_garbage_collect_live()`, `jffs2_garbage_collect_pristine()`, plus specialized rewrite helpers for metadata, dirents, deletion dirents, holes, and data nodes.
- Dependencies: nearly every core subsystem: block lists/accounting, inocache state machine, read/write helpers, compression (`jffs2_compress()`), folio cache, xattr GC hooks, and erase scheduling.
- Integration role: central wear-recovery and space-reclamation engine that keeps append-only storage usable.
- Risks: highest-complexity file in this subset; many paths temporarily drop and reacquire locks; correctness depends on `REF_PRISTINE` vs `REF_NORMAL` semantics; deletion-dirent GC contains extra locking to inspect obsolete nodes safely; failed writes during pristine copy trigger retry logic with fresh allocation.
- Study notes: a useful mental model is three GC modes: copy pristine raw nodes intact, rewrite live inode-associated nodes semantically, or obsolete deletion nodes if they no longer mask older entries.

## `sources/bpf-next/fs/jffs2/ioctl.c`
- Purpose: stub ioctl handler.
- Important symbols/config: `jffs2_ioctl()` always returns `-ENOTTY`.
- Dependencies: only `struct file` and `nodelist.h`.
- Integration role: placeholder hook wired into file and directory `file_operations`.
- Risks: none in current behavior beyond unsupported-user-expectation; comment suggests future attribute/compression controls were intended but not implemented.
- Study notes: any ioctl-based JFFS2 feature is absent in this visible subset.

## `sources/bpf-next/fs/jffs2/jffs2_fs_i.h`
- Purpose: per-inode in-core JFFS2 extension structure.
- Important symbols/config: `struct jffs2_inode_info` with `sem`, `highest_version`, `fragtree`, `metadata`, `dents`, `target`, `inocache`, `flags`, `usercompr`, and embedded `vfs_inode`.
- Dependencies: rbtree, POSIX ACL, mutex, and forward-declared JFFS2 node/cache structures.
- Integration role: carries all filesystem-private inode state used by read/write/GC/build paths.
- Risks: multiple meanings for `metadata` depending on inode type; `target` is cached symlink payload and must stay coherent with metadata rewrites.
- Study notes: the private `sem` is explicitly separate from VFS inode locking to avoid GC deadlocks.

## `sources/bpf-next/fs/jffs2/jffs2_fs_sb.h`
- Purpose: superblock-private JFFS2 state definition.
- Important symbols/config: `struct jffs2_sb_info` fields for MTD binding, global size accounting, GC thread state, block lists, inocache hash/waitqueue/lock, erase coordination, write-buffer support, summary state, mount options, and optional xattr subsystem state.
- Dependencies: MTD layer, workqueues/completions/mutexes/spinlocks/RW semaphores, and optional xattr support.
- Integration role: single control plane object shared across mount, allocation, GC, erase, xattr, and write-buffer code.
- Risks: many counters and list heads must remain perfectly synchronized; several semaphore/lock domains coexist (`alloc_sem`, `erase_completion_lock`, `inocache_lock`, `erase_free_sem`, `wbuf_sem`, optional `xattr_sem`).
- Study notes: reserved-block thresholds (`resv_blocks_*`) are policy knobs used throughout allocation/GC scheduling.

## `sources/bpf-next/fs/jffs2/malloc.c`
- Purpose: object allocation layer for JFFS2 slab caches and wrappers.
- Important symbols/config: slab cache globals, `jffs2_create_slab_caches()`, `jffs2_destroy_slab_caches()`, alloc/free wrappers for full/raw nodes, tmp dnode info, node frags, inode caches, refblocks, and optional xattr objects.
- Dependencies: SLAB allocator, `nodelist.h`, and debug allocation tracing macros.
- Integration role: centralizes allocation policy for common fixed-size JFFS2 objects and initializes refblock sentinels (`REF_EMPTY_NODE`, `REF_LINK_NODE`).
- Risks: cache-creation failure unwinds by destroying possibly partially initialized caches; `jffs2_prealloc_raw_node_refs()` mutates `jeb->allocated_refs` and linked refblock chains and is sensitive to caller ordering.
- Study notes: raw node refs are allocated in blocks sized around 256 bytes, with the last slot reserved as a link/sentinel entry.

## `sources/bpf-next/fs/jffs2/nodelist.c`
- Purpose: core in-memory node/dirent/fragtree/inocache manipulation and raw-node-ref accounting.
- Important symbols/config: `jffs2_add_fd_to_list()`, `jffs2_truncate_fragtree()`, `jffs2_add_full_dnode_to_inode()`, `jffs2_lookup_node_frag()`, inocache add/get/delete/free helpers, raw-node-ref linking/freeing, `jffs2_scan_dirty_space()`, and `__jffs2_ref_totlen()`.
- Dependencies: rbtree helpers, block accounting from `jffs2_sb_info`, debug/paranoia macros, and memory allocators from `malloc.c`.
- Integration role: foundational shared logic used by mount scan, readinode build, writes, truncation, GC, and erase.
- Risks: fragtree update logic is subtle around overlaps, splits, holes, and `REF_PRISTINE` downgrades; duplicate-dirent resolution obsoletes one side based on version; raw-node-ref accounting bugs would corrupt global size counters.
- Study notes: the code distinguishes “full dnodes” from “node fragments”; fragments represent logical byte ranges, while multiple frags may point at one physical node.

## `sources/bpf-next/fs/jffs2/nodelist.h`
- Purpose: central JFFS2 internal header for endianness conversions, raw node/ref/frag/inocache structures, constants, inline helpers, and subsystem prototypes.
- Important symbols/config: endianness macros `cpu_to_je*`/`je*_to_cpu`, raw-node-ref flags (`REF_UNCHECKED`, `REF_OBSOLETE`, `REF_PRISTINE`, `REF_NORMAL`), inode states (`INO_STATE_*`), allocation modes (`ALLOC_*`), block dirtiness macros, core structs (`jffs2_raw_node_ref`, `jffs2_inode_cache`, `jffs2_full_dnode`, `jffs2_full_dirent`, `jffs2_node_frag`, `jffs2_eraseblock`), and wide prototype surface.
- Dependencies: Linux JFFS2 ABI header, private superblock/inode headers, xattr/ACL/summary headers, OS abstraction header (`os-linux.h` or `os-ecos.h`), and `debug.h`.
- Integration role: the shared ABI for nearly all JFFS2 implementation files in this subset.
- Risks: many invariants are encoded in bit-stealing and pointer-terminal conventions, especially `next_in_ino` ending at an inode-cache/xattr object; misuse of ref flags or inode states would cascade widely.
- Study notes: this header is the best entry point for understanding the filesystem’s object model before reading mount, GC, or write code.
