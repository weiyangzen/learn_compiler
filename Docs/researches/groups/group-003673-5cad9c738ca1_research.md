## `sources/bpf-next/fs/squashfs/Kconfig`
- Purpose: exposes SquashFS build-time policy for enabling the filesystem, decompression mode, compression codecs, xattrs, fragment cache sizing, and device-block-size/caching tradeoffs.
- Important config: `SQUASHFS` gates the whole subsystem; `SQUASHFS_FILE_CACHE` vs `SQUASHFS_FILE_DIRECT` chooses copy-through-buffer vs direct-to-page-cache reads; `SQUASHFS_DECOMP_*` and `SQUASHFS_CHOICE_DECOMP_BY_MOUNT` control decompressor parallelism; codec toggles select `ZLIB_INFLATE`, `LZ4_DECOMPRESS`, `LZO_DECOMPRESS`, `XZ_DEC`, `ZSTD_DECOMPRESS`.
- Integration role: the Makefile and many code paths are compiled conditionally from these symbols. `SQUASHFS_MOUNT_DECOMP_THREADS` enables the `threads=` mount option handled in `super.c`.
- Risks: some options materially change runtime semantics and memory use. `SQUASHFS_COMP_CACHE_FULL` increases page-cache retention for compressed blocks; `SQUASHFS_4K_DEVBLK_SIZE` changes I/O granularity; decompressor mode choices affect contention and allocation pressure.
- Study notes: the help text is unusually explicit about performance tradeoffs, and it matches implementation split points in `file_cache.c`, `file_direct.c`, and the `decompressor_*` files.

## `sources/bpf-next/fs/squashfs/Makefile`
- Purpose: defines the SquashFS object graph for Kbuild.
- Important symbols: `obj-$(CONFIG_SQUASHFS) += squashfs.o`; `squashfs-y` lists core objects; conditional additions map directly to Kconfig toggles (`file_cache.o`, `file_direct.o`, decompressor backends, `xattr.o`, codec wrappers).
- Dependencies: depends entirely on Kconfig resolution; no logic beyond object composition.
- Integration role: this is the mechanical link between configuration policy and final module contents.
- Risks: mutually exclusive Kconfig choices must stay consistent with object selection; otherwise unresolved references such as `squashfs_readpage_block()` or missing thread-op instances would surface at link time.
- Study notes: `squashfs.o` is a composite object, not a single source file.

## `sources/bpf-next/fs/squashfs/block.c`
- Purpose: low-level block I/O and decompression entry point for both metadata and data blocks.
- Important symbols: `squashfs_read_data()` is the core read path; `squashfs_bio_read()` builds BIOs over page-cache or newly allocated pages; `copy_bio_to_actor()` handles uncompressed copies; `squashfs_bio_read_cached()` opportunistically inserts pages into `cache_mapping`.
- Dependencies: block layer (`bio`, `block_device`), page cache/folios, `squashfs_page_actor`, `msblk->thread_ops`, and compression flags/macros from `squashfs_fs.h`.
- Integration role: all higher-level metadata/file/xattr readers funnel through this file. It is the bridge from on-disk compressed extents to decompressed buffers/pages.
- Risks: heavy correctness dependence on offset/length arithmetic and metadata-header parsing; `cache_mapping` caching has special-case behavior when device block size equals page size; decompression failures can escalate to `panic()` if `panic_on_errors` is set.
- Study notes: metadata reads first fetch a 2-byte length header, while data-block sizes are supplied externally in inode block lists.

## `sources/bpf-next/fs/squashfs/cache.c`
- Purpose: generic in-memory cache for decompressed metadata, fragments, and optionally datablocks.
- Important symbols: `squashfs_cache_get()/put()` implement refcounted cache lookup/fill/eviction; `squashfs_cache_init()/delete()` allocate per-entry page arrays plus page actors; `squashfs_read_metadata()` walks metadata across compressed blocks; `squashfs_read_table()` reads uncompressed table blobs.
- Dependencies: spinlocks, wait queues, page-sized heap buffers, `squashfs_read_data()`, and `squashfs_page_actor`.
- Integration role: metadata-heavy operations (`inode`, `dir`, `xattr`, fragment lookup) depend on this cache to avoid repeated decompression. `read_page` cache is reused by `file_cache.c`.
- Risks: cache fill runs unlocked, then wakeups reconcile waiters; bugs here affect sleep/wakeup correctness and cache-entry lifetime. `squashfs_read_metadata()` must keep `<block, offset>` advancement exact across block boundaries.
- Study notes: cache entries store decompressed bytes in kmalloc’d page chunks rather than vmalloc, explicitly to avoid vmalloc fragmentation concerns.

## `sources/bpf-next/fs/squashfs/decompressor.c`
- Purpose: decompressor registry and setup glue.
- Important symbols: `decompressor[]` maps compression IDs to backend ops; `squashfs_lookup_decompressor()` resolves the filesystem’s compressor; `get_comp_opts()` optionally reads per-filesystem compressor options; `squashfs_decompressor_setup()` creates the runtime stream through the selected thread-op policy.
- Dependencies: `squashfs_read_data()`, `squashfs_comp_opts()`, backend op tables exported from codec wrappers, and `msblk->thread_ops`.
- Integration role: mount-time selection point between on-disk compression format and runtime decompression engine.
- Risks: unsupported codecs are represented by stub ops with `supported = 0`; comp-option parsing errors abort mount. Stream creation ownership differs by backend, so comp-options lifetime must stay paired with thread-op create/destroy behavior.
- Study notes: LZMA is explicitly recognized but unsupported.

## `sources/bpf-next/fs/squashfs/decompressor.h`
- Purpose: defines the codec backend ABI used by SquashFS.
- Important symbols: `struct squashfs_decompressor` with `init`, `comp_opts`, `free`, `decompress`, metadata fields `id`, `name`, `alloc_buffer`, `supported`; inline `squashfs_comp_opts()`.
- Dependencies: `struct bio`, `struct squashfs_sb_info`, `struct squashfs_page_actor`.
- Integration role: shared contract between `decompressor.c`, thread-policy wrappers, `page_actor`, and codec-specific wrappers.
- Risks: the `alloc_buffer` flag is semantically important for direct-to-page-cache decompression because page actors may need temporary holes filled.
- Study notes: the backend’s `decompress()` takes an already-prepared BIO and writes through a page actor rather than returning an allocated buffer.

## `sources/bpf-next/fs/squashfs/decompressor_multi.c`
- Purpose: thread-op implementation that allows multiple decompressor instances with dynamic allocation and a shared free-list.
- Important symbols: `struct squashfs_stream` holds shared `comp_opts`, mutex, available stream list, wait queue; `get_decomp_stream()` allocates or waits; `put_decomp_stream()` returns a stream; `squashfs_decompressor_multi` exports thread ops.
- Dependencies: list API, mutexes, wait queues, `msblk->decompressor->init/free/decompress`.
- Integration role: selected either at compile time or through `threads=` mount policy; used by `block.c` through `msblk->thread_ops`.
- Risks: concurrency and allocation-pressure path is subtle. When allocation fails or max count is reached, callers wait for list non-emptiness. `max_thread_num` bounds decompressor proliferation.
- Study notes: maximum default concurrency is `num_online_cpus() * 2`, motivated by overlapping CPU decompression with pending I/O.

## `sources/bpf-next/fs/squashfs/decompressor_multi_percpu.c`
- Purpose: thread-op implementation with one decompressor per CPU, protected by `local_lock_t`.
- Important symbols: per-CPU `struct squashfs_stream { stream, lock }`; `squashfs_decompressor_create()` allocates and initializes all possible CPUs; `squashfs_decompressor_percpu` exports ops.
- Dependencies: percpu allocator/APIs, local locks, backend codec ops.
- Integration role: lower-contention alternative to the shared pool in `decompressor_multi.c`, with fixed upper bound `num_possible_cpus()`.
- Risks: all possible CPUs are provisioned at mount time, so memory footprint scales with CPU count. Locking is per-CPU, not global, so misuse of current-CPU assumptions would be dangerous.
- Study notes: comp-options are freed once all per-CPU streams are created because each backend instance gets initialized from the same parsed options.

## `sources/bpf-next/fs/squashfs/decompressor_single.c`
- Purpose: simplest thread-op implementation: a single shared decompressor instance serialized by mutex.
- Important symbols: `struct squashfs_stream { stream, mutex }`; `squashfs_decompress()` wraps backend decompression under the mutex; `squashfs_decompressor_single` exports ops.
- Dependencies: mutexes and codec backend ops.
- Integration role: baseline decompression mode and fallback default in `super.c` when `CONFIG_SQUASHFS_DECOMP_SINGLE` is selected.
- Risks: obvious contention point on parallel reads; correctness is simpler because stateful backend streams never run concurrently.
- Study notes: this mode also frees `comp_opts` immediately after stream creation.

## `sources/bpf-next/fs/squashfs/dir.c`
- Purpose: directory iteration (`readdir`) implementation.
- Important symbols: `get_dir_index_using_offset()` uses optional on-disk directory indexes to seek close to `ctx->pos`; `squashfs_readdir()` emits synthetic `"."` and `".."`, then reads directory headers and entries from metadata.
- Dependencies: `squashfs_read_metadata()`, inode-private fields in `squashfs_inode_info`, VFS `dir_emit()`.
- Integration role: file operations for directories via `squashfs_dir_ops`.
- Risks: the external `ctx->pos` is intentionally offset by 3 from on-disk layout due to synthetic entries; broken size/type/count validation falls back to logging and returning 0, which hides hard errors from user space.
- Study notes: directory entries are grouped under headers carrying shared start-block and inode-number bases for compression efficiency.

## `sources/bpf-next/fs/squashfs/export.c`
- Purpose: NFS/exportfs support through inode-number to on-disk-location lookup tables.
- Important symbols: `squashfs_inode_lookup()`, `squashfs_export_iget()`, `squashfs_fh_to_dentry()`, `squashfs_fh_to_parent()`, `squashfs_get_parent()`, and `squashfs_read_inode_lookup_table()`.
- Dependencies: exportfs, dcache aliasing, `squashfs_iget()`, metadata-table reads.
- Integration role: mounted only when the filesystem image includes a lookup table; `super.c` installs `sb->s_export_op`.
- Risks: lookup-table sanity checks are strict and required for safe random inode resolution from file handles.
- Study notes: unlike ordinary pathname traversal, export resolution cannot rely on directory-encoded inode locations, hence the extra table.

## `sources/bpf-next/fs/squashfs/file.c`
- Purpose: regular-file read path, readahead, sparse-block handling, and SEEK_HOLE/SEEK_DATA support.
- Important symbols: meta-index cache (`locate_meta_index`, `empty_meta_index`, `fill_meta_index`) accelerates traversal of large file block lists; `read_blocklist_ptrs()` resolves a file block to its compressed on-disk location; `squashfs_read_folio()` and `squashfs_readahead()` drive actual reads; `seek_hole_data()` scans sparse extents.
- Dependencies: metadata cache, fragment cache, page actor helpers, selected `squashfs_readpage_block()` implementation, VFS folio/readahead APIs.
- Integration role: core file data path for all regular files; plugs into `squashfs_aops` and `squashfs_file_operations`.
- Risks: cache-index math is dense and tied to filesystem block size and metadata-cache sizing; sparse block value `0` is overloaded as a hole; readahead must coordinate partially present pages and fragment tails carefully.
- Study notes: the meta-index cache is an optimization for large files only and is allocated lazily.

## `sources/bpf-next/fs/squashfs/file_cache.c`
- Purpose: datablock read strategy that decompresses into an intermediate cache entry and then copies into page cache.
- Important symbols: `squashfs_readpage_block()`.
- Dependencies: `squashfs_get_datablock()`, `squashfs_copy_cache()`, read-page cache from `cache.c`.
- Integration role: selected by `CONFIG_SQUASHFS_FILE_CACHE`; complements `file.c`’s generic higher-level read logic.
- Risks: extra memcpy and cache-entry pressure, but simpler page handling than direct decompression.
- Study notes: this is the “traditional” path described in Kconfig.

## `sources/bpf-next/fs/squashfs/file_direct.c`
- Purpose: datablock read strategy that decompresses directly into page-cache pages.
- Important symbols: `squashfs_readpage_block()` collects relevant pages for the filesystem block, builds a special page actor, calls `squashfs_read_data()`, then marks pages uptodate.
- Dependencies: page cache grabbing, `squashfs_page_actor_init_special()`, direct decompression support from page actors/backends.
- Integration role: selected by `CONFIG_SQUASHFS_FILE_DIRECT`; avoids the extra memcpy from `file_cache.c`.
- Risks: more complex partial-page handling and error cleanup; gaps in grabbed pages rely on actor temp-buffer semantics for backends with `alloc_buffer`.
- Study notes: it may skip pages already uptodate within the same SquashFS block.

## `sources/bpf-next/fs/squashfs/fragment.c`
- Purpose: fragment-table lookup for tail-packed file ends.
- Important symbols: `squashfs_frag_lookup()` resolves fragment index to on-disk block and size; `squashfs_read_fragment_index_table()` reads and validates the in-memory fragment index table.
- Dependencies: fragment index arrays in `squashfs_sb_info`, metadata cache/table reads.
- Integration role: regular-file inode parsing and fragment-backed reads use this layer.
- Risks: relatively light sanity checking compared with inode/id lookup tables; correctness depends on caller-supplied `fragment` being within `msblk->fragments`.
- Study notes: fragment tables exist because multiple file tails may be packed into shared compressed blocks.

## `sources/bpf-next/fs/squashfs/id.c`
- Purpose: UID/GID lookup-table handling.
- Important symbols: `squashfs_get_id()` converts inode-stored uid/gid indexes into 32-bit IDs; `squashfs_read_id_index_table()` validates the lookup-table index area.
- Dependencies: metadata reads and `id_table` in `squashfs_sb_info`.
- Integration role: `inode.c` calls it during inode materialization.
- Risks: malformed tables can corrupt ownership reporting, so mount-time range/order checks are important.
- Study notes: IDs are stored indirectly for space efficiency; on-disk inode fields hold indexes, not raw IDs.

## `sources/bpf-next/fs/squashfs/inode.c`
- Purpose: inode instantiation from on-disk SquashFS inode formats.
- Important symbols: `squashfs_new_inode()` fills common VFS metadata; `squashfs_iget()` wraps `iget_locked`; `squashfs_read_inode()` parses all inode variants and wires VFS ops/state.
- Dependencies: metadata cache, ID table, fragment lookup, xattr lookup, inode-private storage, file/dir/symlink ops.
- Integration role: central translation layer from SquashFS ABI structs to live VFS inodes, used at mount for root and later for lookups/export.
- Risks: large switch over many inode types; multiple sanity checks guard corrupt images (zero inode number, impossible fragment alignment, oversize symlink, bad type). Missing or wrong xattr table state changes block accounting.
- Study notes: the on-disk inode number used by VFS (`i_ino`) is distinct from the 48-bit `<block,offset>` inode locator used internally.

## `sources/bpf-next/fs/squashfs/lz4_wrapper.c`
- Purpose: LZ4 codec backend.
- Important symbols: `lz4_comp_opts()` validates the on-disk LZ4 legacy-format option block; `lz4_init()` allocates separate input/output vmalloc buffers; `lz4_uncompress()` stages BIO contents into `input`, calls `LZ4_decompress_safe`, then copies to actor pages.
- Dependencies: kernel LZ4 API, page actors, BIO segment iteration.
- Integration role: registered as `squashfs_lz4_comp_ops` when `CONFIG_SQUASHFS_LZ4=y`.
- Risks: full compressed input is copied into a temporary buffer first; only “legacy” LZ4 format is accepted.
- Study notes: `alloc_buffer = 0`, so direct page actors are expected to supply actual destination pages or tolerate holes without extra temp allocation.

## `sources/bpf-next/fs/squashfs/lzo_wrapper.c`
- Purpose: LZO codec backend.
- Important symbols: `lzo_init()/lzo_free()`, `lzo_uncompress()` using `lzo1x_decompress_safe`.
- Dependencies: kernel LZO API, vmalloc’d input/output buffers, page actors.
- Integration role: registered as `squashfs_lzo_comp_ops`.
- Risks: like LZ4, it copies BIO contents into a contiguous temporary input buffer first; decompression returns `-EIO` on any LZO failure without finer classification.
- Study notes: unlike LZ4/XZ, there is no compressor-options parser here.

## `sources/bpf-next/fs/squashfs/namei.c`
- Purpose: pathname lookup within a directory.
- Important symbols: `get_dir_index_using_name()` scans optional directory indexes by filename; `squashfs_lookup()` walks headers and entries until match or alphabetical cutoff, then constructs inode locator with `SQUASHFS_MKINODE()`.
- Dependencies: directory metadata layout, `squashfs_read_metadata()`, `squashfs_iget()`, dcache alias splicing.
- Integration role: `squashfs_dir_inode_ops.lookup`.
- Risks: lookup short-circuits based on first-character ordering and exact string match assumptions; corrupted directory metadata yields `-EIO`.
- Study notes: directories are sorted alphabetically on disk, and the index is a coarse per-metablock accelerator rather than a full tree.

## `sources/bpf-next/fs/squashfs/page_actor.c`
- Purpose: implements the abstraction used by decompressors to emit output either into cached heap buffers or directly into page-cache pages.
- Important symbols: buffer actor (`squashfs_page_actor_init()`), direct actor (`squashfs_page_actor_init_special()`), internal page-advance helpers (`handle_next_page`, `direct_*`, `cache_*`).
- Dependencies: page mapping APIs, `msblk->decompressor->alloc_buffer`.
- Integration role: decouples decompressor backends from the exact output destination model chosen by higher-level read code.
- Risks: callers must not sleep between `squashfs_first_page()` and `squashfs_finish_page()`; direct actor behavior for missing pages depends on `alloc_buffer` and may return `ERR_PTR(-ENOMEM)` or a temp buffer.
- Study notes: `last_page` tracking is used by callers to zero-fill trailing bytes only when the actor consumed the expected page sequence.

## `sources/bpf-next/fs/squashfs/page_actor.h`
- Purpose: declares `struct squashfs_page_actor` and inline helpers.
- Important symbols: union of `buffer` vs `page`, function pointers for first/next/finish, `tmp_buffer`, `alloc_buffer`, `next_index`, `returned_pages`, `last_page`; inline `squashfs_page_actor_free()`.
- Dependencies: page actor users across block/decompressor/file code.
- Integration role: lightweight ABI between higher-level readers and codec backends.
- Risks: `squashfs_page_actor_free()` signals incomplete traversal by returning `ERR_PTR(-EIO)` instead of a page, so callers must test with `IS_ERR()`.
- Study notes: `squashfs_actor_nobuff()` can disable temp-buffer use after actor creation.

## `sources/bpf-next/fs/squashfs/squashfs.h`
- Purpose: internal public header for the SquashFS subsystem.
- Important symbols: logging macros, `SQUASHFS_READ_PAGES` policy macro, function prototypes, `struct squashfs_decompressor_thread_ops`.
- Dependencies: configuration symbols and types from other SquashFS headers.
- Integration role: ties all source files together and centralizes the build-dependent thread-op exports.
- Risks: `SQUASHFS_READ_PAGES` becomes `0` when direct file decompression is configured, which disables allocation of the read-page cache path.
- Study notes: many files include this header as the internal API surface rather than including each other directly.

## `sources/bpf-next/fs/squashfs/squashfs_fs.h`
- Purpose: on-disk format definitions, constants, and helper macros.
- Important symbols: filesystem version and limits, compression IDs, compressed/uncompressed bit macros, inode/fragment/lookup/xattr table arithmetic, on-disk structs (`squashfs_super_block`, inode variants, dir structs, fragment/xattr structs), `squashfs_block_size()`.
- Dependencies: endian helpers and generic kernel integer types.
- Integration role: this is the SquashFS ABI contract every parser in the directory consumes.
- Risks: many arithmetic helpers assume exact table layout; `squashfs_block_size()` rejects sizes with upper bits set, serving as a corruption check.
- Study notes: several “table of metadata block pointers” formats share the same pattern: a small uncompressed index table points at compressed metadata blocks.

## `sources/bpf-next/fs/squashfs/squashfs_fs_i.h`
- Purpose: private inode extension structure.
- Important symbols: `struct squashfs_inode_info` fields for start/offset/xattr metadata plus a union for file-fragment vs directory-index state; inline `squashfs_i()`.
- Dependencies: embeds `struct inode`.
- Integration role: all SquashFS inode operations use this to carry parsed on-disk state into later file/dir/xattr paths.
- Risks: the union means regular-file and directory interpretations are exclusive; callers must respect inode type.
- Study notes: `start`/`offset` are overloaded across file, directory, and symlink contexts.

## `sources/bpf-next/fs/squashfs/squashfs_fs_sb.h`
- Purpose: private superblock and cache-entry state.
- Important symbols: `struct squashfs_cache`, `struct squashfs_cache_entry`, `struct squashfs_sb_info`.
- Dependencies: cache/page actor types, decompressor-thread ops, meta-index structs from `squashfs_fs.h`.
- Integration role: all runtime mount state lives here: caches, tables, decompressor selection, mount policy, table offsets, counts, and flags.
- Risks: ownership/lifetime is manual and spread across mount failure paths and `put_super`.
- Study notes: `cache_mapping` is a synthetic inode mapping used only for compressed-block caching in `block.c`.

## `sources/bpf-next/fs/squashfs/super.c`
- Purpose: mount-time initialization, fs-context parameter parsing, statfs/show_options hooks, inode-cache setup, and module registration.
- Important symbols: mount options `errors=` and `threads=`; `squashfs_fill_super()` performs all validation/allocation; `supported_squashfs_filesystem()` checks version and codec support; `squashfs_put_super()` frees runtime state.
- Dependencies: block device mount helpers, all SquashFS table readers, decompressor setup, xattr support, VFS super operations.
- Integration role: orchestration point that wires every other SquashFS component together.
- Risks: long failure path with many partially initialized resources; mount behavior depends on both compile-time and runtime decompressor-thread policy. Sanity checks on `bytes_used`, block size/log, root inode, and table ordering are the primary corruption barrier.
- Study notes: when device block size equals page size, mount creates a synthetic inode solely to back compressed-block page-cache reuse.

## `sources/bpf-next/fs/squashfs/symlink.c`
- Purpose: read symlink contents from inode-table metadata.
- Important symbols: `squashfs_symlink_read_folio()` walks metadata blocks manually via cache entries; `squashfs_symlink_aops`; `squashfs_symlink_inode_ops`.
- Dependencies: metadata cache, page mapping, `page_get_link`.
- Integration role: symlink targets are stored inline in metadata rather than separate data blocks, so this is a specialized read path distinct from regular files.
- Risks: uses `kmap_local_folio()` inside a loop and intentionally avoids `squashfs_read_metadata()` because that helper may sleep. Symlink length is already capped in `inode.c`.
- Study notes: if target data crosses metadata-block boundaries, it repeatedly reacquires cache entries.

## `sources/bpf-next/fs/squashfs/xattr.c`
- Purpose: xattr enumeration and retrieval.
- Important symbols: `squashfs_listxattr()`, `squashfs_xattr_get()`, per-namespace `xattr_handler`s for user/trusted/security, `squashfs_xattr_handler()`.
- Dependencies: xattr metadata layout, metadata cache, inode-private xattr locator fields, capability checks for trusted xattrs.
- Integration role: attached through `sb->s_xattr` and inode ops where applicable.
- Risks: xattr parsing must correctly skip either inline or out-of-line values (`SQUASHFS_XATTR_VALUE_OOL`); malformed sizes can cascade into bad reads. Trusted namespace visibility is privilege-gated.
- Study notes: handlers expose namespace prefixing, but actual name/value bytes still live in SquashFS-specific metadata format.

## `sources/bpf-next/fs/squashfs/xattr.h`
- Purpose: compile-time xattr interface shim.
- Important symbols: real declarations under `CONFIG_SQUASHFS_XATTR`; fallback inline `squashfs_read_xattr_id_table()` and `squashfs_xattr_lookup()` otherwise; `squashfs_listxattr`/`squashfs_xattr_handlers` become `NULL` in the stub case.
- Dependencies: `squashfs_read_table()` for the non-xattr-enabled fallback that still reads the table header.
- Integration role: lets the filesystem mount images with xattrs even when xattr support is disabled, while downgrading behavior.
- Risks: fallback returns `-ENOTSUPP` after reading enough to locate the xattr table, so mount code must treat that specially, which `super.c` does.
- Study notes: this header captures an important policy distinction: “xattrs present but ignored” is allowed.

## `sources/bpf-next/fs/squashfs/xattr_id.c`
- Purpose: translates inode xattr IDs into actual xattr-table locations and sizes; reads the xattr-ID index table.
- Important symbols: `squashfs_xattr_lookup()` and `squashfs_read_xattr_id_table()`.
- Dependencies: metadata cache, xattr table pointers in `squashfs_sb_info`.
- Integration role: used by `inode.c` during inode materialization to populate xattr metadata, which `xattr.c` later consumes.
- Risks: mount-time validation is strict because a bad xattr-ID table would corrupt all later xattr traversals.
- Study notes: unlike id/fragment/inode lookup tables, xattr indexing starts with a small header struct that points to the real xattr table and counts IDs.

## `sources/bpf-next/fs/squashfs/xz_wrapper.c`
- Purpose: XZ codec backend with optional filesystem-specific dictionary settings.
- Important symbols: `squashfs_xz_comp_opts()` validates dictionary-size encoding; `squashfs_xz_init()` creates `xz_dec`; `squashfs_xz_uncompress()` streams BIO segments through `xz_dec_run()` into page-actor output.
- Dependencies: kernel XZ API, bit helpers (`ffs`), page actors.
- Integration role: registered as `squashfs_xz_comp_ops`.
- Risks: `alloc_buffer = 1`, so direct page actors may allocate temp pages for gaps. Dictionary-size validation is essential because malformed values would otherwise drive decompressor allocation/state.
- Study notes: XZ decompression is truly streamed from BIO pages to output pages, unlike the LZ4/LZO wrappers that first flatten input.

## `sources/bpf-next/fs/squashfs/zlib_wrapper.c`
- Purpose: zlib codec backend.
- Important symbols: `zlib_init()` allocates a zlib workspace; `zlib_uncompress()` incrementally inflates BIO input into actor pages; `squashfs_zlib_comp_ops`.
- Dependencies: kernel zlib API, vmalloc workspace, page actors.
- Integration role: default codec backend for standard SquashFS images.
- Risks: `zlib_inflateInit()`/`inflateEnd()` lifecycle must stay balanced per decompression call; `alloc_buffer = 1` means direct-page mode may rely on temp buffers for skipped pages.
- Study notes: unlike XZ, there are no filesystem-specific compression options here.

## `sources/bpf-next/fs/squashfs/zstd_wrapper.c`
- Purpose: Zstandard codec backend.
- Important symbols: `struct workspace`, `zstd_init()` allocating a reusable dstream workspace sized by max(block size, metadata size), `zstd_uncompress()` using `zstd_decompress_stream()`.
- Dependencies: kernel zstd API, vmalloc workspace, page actors.
- Integration role: registered as `squashfs_zstd_comp_ops`.
- Risks: output accounting is subtle (`total_out` adjusted around `out_buf.pos` each iteration); like zlib/XZ it sets `alloc_buffer = 1`.
- Study notes: workspace is reused across calls, but the actual `zstd_dstream` is reinitialized for each decompression.

## `sources/bpf-next/fs/stack.c`
- Purpose: generic VFS helpers for stackable filesystems to copy inode size and attributes from a lower inode.
- Important symbols: `fsstack_copy_inode_size()`, `fsstack_copy_attr_all()`.
- Dependencies: inode locking, size/i_blocks accessors, export symbols.
- Integration role: no direct SquashFS-specific linkage is visible here; this is generic fs infrastructure in the same repository subset.
- Risks: 32-bit lock commentary is the main point: helpers intentionally protect torn reads/writes of `i_size` and `i_blocks`.
- Study notes: useful reference for how VFS expects inode field copying to handle SMP/preemption corner cases.

## `sources/bpf-next/fs/stat.c`
- Purpose: generic VFS stat/statx/readlink syscall plumbing and attribute-fill helpers.
- Important symbols: `generic_fillattr()`, `vfs_getattr[_nosec]()`, `vfs_statx_path()`, syscall adapters (`stat`, `newfstatat`, `statx`, compat variants), inode byte-accounting helpers.
- Dependencies: VFS path lookup, security hooks, idmapped mounts, user-copy code, tracepoints.
- Integration role: SquashFS likely relies on the generic getattr path because no SquashFS-specific `getattr` implementation is visible in this subset; its `statfs` hook is separate in `super.c`.
- Risks: very broad ABI surface with many compat structs. For filesystem implementers, the important risk is omission: if no inode `getattr` is provided, VFS will report what is currently in the inode.
- Study notes: `generic_fillattr()` maps uid/gid through the mount idmap, which matters because SquashFS sets raw inode ownership in `inode.c`.

## `sources/bpf-next/fs/statfs.c`
- Purpose: generic VFS `statfs`/`fstatfs` syscall dispatch and mount/superblock flag reporting.
- Important symbols: `vfs_statfs()`, `statfs_by_dentry()`, `calculate_f_flags()`, syscall wrappers and compat adapters.
- Dependencies: security hooks, path lookup, mount/superblock flags, user-copy.
- Integration role: `super.c` provides `squashfs_statfs()` via `super_operations`; this file is the generic syscall-side consumer of that callback.
- Risks: user ABI conversion paths must guard overflow on 32-bit and compat structs; filesystem-specific `statfs` implementations need to fill enough fields for these adapters.
- Study notes: mount flags and superblock flags are merged into `f_flags`, so SquashFS’s read-only nature surfaces here through `SB_RDONLY`/mount flags.
