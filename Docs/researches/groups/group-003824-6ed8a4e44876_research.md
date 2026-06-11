## `sources/bpf-next/include/linux/ww_mutex.h`
- Purpose: declares the kernel wound/wait mutex API, a deadlock-avoidance locking scheme for acquiring multiple related locks in arbitrary order.
- Important symbols: `struct ww_class` holds the global stamp counter and lockdep class keys; `struct ww_mutex` wraps either `mutex` or `rt_mutex` depending on `CONFIG_PREEMPT_RT`; `struct ww_acquire_ctx` tracks the current task, acquisition stamp, acquired count, wounded/wait-die state, and several debug/lockdep-only fields.
- Configuration: `DEBUG_WW_MUTEXES` is enabled from mutex or RT mutex debug configs; `WW_MUTEX_BASE` switches implementation between `mutex` and `rt_mutex`; extra state appears under `CONFIG_DEBUG_LOCK_ALLOC` and `CONFIG_DEBUG_WW_MUTEX_SLOWPATH`.
- API shape: inline setup/teardown helpers (`ww_mutex_init`, `ww_acquire_init/done/fini`, `ww_mutex_destroy`, `ww_mutex_is_locked`) surround extern runtime operations (`ww_mutex_lock*`, `ww_mutex_unlock`, `ww_mutex_trylock`). `ww_mutex_lock_slow*()` are readability helpers for the post-`-EDEADLK` retry path.
- Dependencies/integration: built on `<linux/mutex.h>`, `<linux/rtmutex.h>`, lockdep annotations, `current`, and atomic stamps. The lockdep maps in `ww_acquire_ctx` show this header is tightly integrated with kernel lock validation.
- Risks: correctness depends on strict protocol: same class for context and mutex, no mixed contextless/contextful locking, same-task lifecycle for the context, and all locks dropped before slowpath retry. Debug-only state (`contending_lock`, `done_acquire`) suggests many misuse cases are only caught with validation configs enabled.
- Study notes: the key semantic outputs are `0`, `-EDEADLK`, and `-EALREADY`; read callers with those branches in mind. The `stamp` plus `is_wait_die` field shows both wound/wait and wait/die policy selection are encoded at class/context level.

## `sources/bpf-next/include/linux/wwan.h`
- Purpose: public WWAN core API for modem-style character ports and WWAN network link registration.
- Important symbols: `enum wwan_port_type` enumerates exposed user-facing port roles; `struct wwan_port_ops` defines low-level `start`, `stop`, `tx`, and optional blocking/poll TX hooks; `struct wwan_port_caps` describes fragment/headroom constraints; `struct wwan_ops` defines network-device creation/removal hooks.
- Port integration: `wwan_create_port()`/`wwan_remove_port()` register a port against a shared parent device; `wwan_port_rx()` feeds incoming data to the core; `wwan_port_txoff()`/`wwan_port_txon()` implement flow-control signaling; `wwan_port_get_drvdata()` returns driver-private state.
- Netdev integration: `struct wwan_netdev_priv` reserves `link_id` plus tail-allocated driver storage; `wwan_netdev_drvpriv()` extracts that storage from `netdev_priv()`. `WWAN_NO_DEFAULT_LINK` disables automatic default link creation.
- Dependencies: ties together `device`, `net_device`, `sk_buff`, `poll`, and rtnetlink/newlink concepts via `netlink_ext_ack` and `list_head`.
- Configuration: `CONFIG_WWAN_DEBUGFS` gates debugfs helpers; otherwise the stubs return `ERR_PTR(-ENODEV)` / no-op.
- Risks: API ownership/lifetime are important but not enforced here. `tx` is explicitly non-blocking while `tx_blocking` is optional, so callers/drivers must not conflate those paths. `caps` is passed as mutable `struct wwan_port_caps *`, so callers should check whether implementations retain or copy it in the source.
- Study notes: this header is mostly a contract boundary. To understand behavior, pair it with WWAN core implementation and a concrete port driver.

## `sources/bpf-next/include/linux/xarray.h`
- Purpose: main public header for the kernel XArray, a lock-aware, RCU-friendly indexed container replacing radix-tree style use cases.
- Important encoding helpers: low bits classify entries as plain pointers, value entries (`xa_mk_value`/`xa_to_value`), tagged pointers (`xa_tag_pointer`), or internal entries (`xa_mk_internal`). Special internals include `XA_ZERO_ENTRY` and `XA_RETRY_ENTRY`; `xa_is_err()`/`xa_err()` map some internal values to errno-like results.
- Core structures: `struct xarray` holds `xa_lock`, `xa_flags`, and the RCU head pointer; `struct xa_node` is the internal tree node with slots and per-mark bitmaps; `struct xa_state` is the advanced cursor/walk state used by the xas API.
- Configuration: flags such as `XA_FLAGS_ALLOC`, `XA_FLAGS_ALLOC1`, `XA_FLAGS_LOCK_IRQ/BH`, and mark bits alter allocator and locking behavior. `CONFIG_XARRAY_MULTI` gates multi-index entry support; `CONFIG_BASE_SMALL` changes `XA_CHUNK_SHIFT`; `XA_DEBUG` enables dump+BUG assertions.
- API layers: the normal API (`xa_load/store/erase/find/alloc/reserve/...`) wraps lock acquisition and may sleep on allocation. The advanced API (`xas_*`) exposes lower-level traversal, mark handling, retries, splitting, and callbacks for page-cache/swap-cache style users.
- Dependencies/integration: relies on RCU, spinlocks, lockdep, GFP allocation semantics, bit operations, and optional `list_lru` callbacks. The extensive inline wrappers show the header is performance-sensitive and intended to be compiled directly into callers.
- Risks: entry tagging is subtle. Storing internal entries through the normal API is explicitly forbidden; callers must distinguish NULL vs reserved zero entries; retry entries require restart logic; some helpers may drop locks to allocate memory. Multi-index behavior adds sibling entries, which complicates traversal and reload semantics.
- Study notes: separate “normal API” from “advanced API” mentally. The most important invariants are the low-bit entry encoding, lock/RCU expectations, and the difference between `xa_*` convenience wrappers and `__xa_*` functions that require the caller to hold `xa_lock`.

## `sources/bpf-next/include/linux/xattr.h`
- Purpose: VFS-facing extended attribute declarations plus simple in-memory xattr helpers.
- Important symbols: `struct xattr_handler` defines per-namespace matching and `get`/`set`/`list` hooks; `struct xattr` is a simple name/value pair; `is_posix_acl_xattr()` recognizes ACL attribute names; `xattr_handler_can_list()` centralizes handler listability checks.
- VFS API surface: declares `vfs_getxattr`, `vfs_setxattr`, `vfs_removexattr`, list helpers, and locked/noperm variants. `xattr_full_name()` and `xattr_prefix()` support namespace composition.
- Simple xattr storage: `struct simple_xattrs` wraps an `rhashtable`; `struct simple_xattr` stores name plus counted flexible-array value; limits are modeled by `struct simple_xattr_limits` with count and byte totals. Helpers cover alloc/free/get/set/list/add and lazy allocation.
- Configuration/ABI details: `XATTR_ARGS_SIZE_VER0` / `XATTR_ARGS_SIZE_LATEST` version constants look like userspace ABI sizing hooks. `value[] __counted_by(size)` documents bounds to the compiler/hardening tooling.
- Dependencies: `slab`, `spinlock`, `mm`, `rhashtable`, `user_namespace`, and UAPI `linux/xattr.h`.
- Risks: listability and namespace permission logic are only partly visible here; wrong handler matching or prefix assumptions can cause exposure bugs. The “simple” helpers impose hard limits (`SIMPLE_XATTR_MAX_NR`, `SIMPLE_XATTR_MAX_SIZE`) that callers must honor. Memory ownership is explicit and important, especially with RCU-free paths.
- Study notes: this header is split between VFS contract declarations and a reusable lightweight backing store. The `DEFINE_CLASS(simple_xattr, ...)` and `DEFINE_CLASS(simple_xattrs, ...)` macros show the kernel’s scoped cleanup pattern for these objects.

## `sources/bpf-next/include/linux/xxhash.h`
- Purpose: exposes kernel xxHash interfaces for fast 32-bit, 64-bit, and streaming hashing.
- Important symbols: single-shot APIs `xxh32()` and `xxh64()`; `xxhash()` chooses `xxh64` on 64-bit kernels and `xxh32` otherwise; `struct xxh64_state` is the opaque-but-sized streaming state used with `xxh64_reset()`, `xxh64_update()`, and `xxh64_digest()`.
- Dependencies/configuration: only includes `<linux/types.h>`, but `xxhash()` depends on `BITS_PER_LONG` for word-size dispatch.
- Integration role: provides a stable kernel wrapper around a known external hash algorithm without exposing implementation details here. The state struct layout allows stack/static embedding without heap allocation.
- Risks: callers must not inspect or mutate `struct xxh64_state` fields directly despite them being visible. `xxhash()` is intentionally machine-word-size dependent, so persisted or cross-machine hashes should use `xxh32`/`xxh64` explicitly instead.
- Study notes: this header is intentionally thin. The main thing to remember is the portability distinction between fixed-width hashes and the convenience `xxhash()` selector.

## `sources/bpf-next/include/linux/xz.h`
- Purpose: public API for kernel/user standalone XZ decompression, plus a separate MicroLZMA decoder API.
- Important symbols: `enum xz_mode` selects `XZ_SINGLE`, `XZ_PREALLOC`, or `XZ_DYNALLOC`; `enum xz_ret` defines progress, end, format, memory, and corruption outcomes; `struct xz_buf` is the shared input/output cursor buffer.
- Main decoder API: opaque `struct xz_dec` with `xz_dec_init()`, `xz_dec_run()`, `xz_dec_reset()`, and `xz_dec_end()`. The comments are unusually detailed and define the behavioral contract for single-call vs multi-call decoding.
- MicroLZMA API: separate opaque `struct xz_dec_microlzma` with alloc/reset/run/end calls. It has tighter return semantics (`XZ_OK`, `XZ_STREAM_END`, `XZ_DATA_ERROR`) and special rules such as `b->out == NULL` support in `XZ_PREALLOC`.
- Configuration: `XZ_INTERNAL_CRC32` auto-selects standalone CRC32 support for non-kernel builds or boot-time use, exposing `xz_crc32_init()` and `xz_crc32()` only when needed.
- Dependencies: minimal type headers only; the API is intentionally usable both in-kernel and outside the kernel.
- Risks: mode semantics materially change memory behavior and error handling. `XZ_SINGLE` can leave output undefined on failure, while MicroLZMA `XZ_SINGLE` behaves like a limited multi-call mode. Incorrect `dict_max`, `dict_size`, or claimed compressed/uncompressed sizes can trigger data errors or infinite-loop risks if callers ignore the progress contract.
- Study notes: most of the “implementation” here is in the comments. When reviewing callers, verify they interpret `XZ_BUF_ERROR` and `XZ_OK` according to the selected mode and decoder family.

## `sources/bpf-next/include/linux/zconf.h`
- Purpose: compact kernel copy of zlib configuration constants and base typedefs.
- Important symbols: `MAX_MEM_LEVEL`, `MAX_WBITS`, `DEF_WBITS`, and `DEF_MEM_LEVEL` define compression/decompression workspace defaults; `Byte`, `uInt`, `uLong`, and `voidp` provide classic zlib type aliases.
- Integration role: included by `linux/zlib.h` to pin the in-kernel zlib ABI/configuration expectations.
- Risks: changing `MAX_WBITS` or `MAX_MEM_LEVEL` affects memory usage and compression behavior; the comments explicitly note gzip/minigzip compatibility implications.
- Study notes: this file is mostly compatibility scaffolding, not logic. It matters because the kernel zlib wrapper still uses historical zlib naming and sizing conventions.

## `sources/bpf-next/include/linux/zlib.h`
- Purpose: kernel-adapted zlib API for deflate/inflate with preallocated workspace requirements and a few kernel-specific additions.
- Important symbols: `z_stream` is the central state object with input/output cursors, totals, checksum, `state`, and a required caller-provided `workspace`; status/flush constants mirror zlib with kernel-specific `Z_PACKET_FLUSH`; helper macros `zlib_deflateInit` and `zlib_inflateInit` map to the `Init2` variants.
- Kernel-specific differences: comments say memory allocation is performed in advance; `zlib_inflateIncomp()` is added for incompressible data insertion; `zlib_inflate_blob()` provides a utility one-shot unpack helper.
- Workspace API: `zlib_deflate_workspacesize()` and `zlib_inflate_workspacesize()` tell callers how much storage to place in `stream->workspace` before init. `deflateBound()` gives a worst-case compressed size estimate.
- Main API surface: `zlib_deflate*`, `zlib_inflate*`, reset/end functions, optional DFLTCC query (`zlib_deflate_dfltcc_enabled()`), and advanced `Init2` entry points.
- Dependencies: builds on `linux/zconf.h`; otherwise this is mostly a contract header with extensive embedded documentation from zlib.
- Risks: this is not stock userspace zlib behavior. Callers must supply workspace correctly, obey flush semantics, and handle the kernel-only variants. The stream comment still references `zalloc`/`zfree`, but those fields are absent from the visible `z_stream`, so readers should treat some inherited documentation as partially stale relative to this kernelized API.
- Study notes: focus on the actual visible ABI, not every copied comment. The key kernel adaptation is “workspace-first” operation instead of allocator callbacks embedded in the stream.

## `sources/bpf-next/include/linux/zorro.h`
- Purpose: Linux kernel bus definitions for Amiga Zorro AutoConfig devices and drivers.
- Important symbols: `struct zorro_dev` models a discovered device with ROM info, ID, generic `device`, slot addressing, name, and resource; `struct zorro_driver` wraps match table, `probe`/`remove`, and embedded `device_driver`.
- Discovery/registration: extern globals `zorro_num_autocon`, `zorro_autocon`, and `zorro_autocon_init[]` expose boot-discovered devices; APIs include `zorro_register_driver()`, `zorro_unregister_driver()`, and `zorro_find_device()`. `zorro_for_each_dev()` iterates the discovered device array.
- Resource helpers: `zorro_resource_*` macros expose the backing `resource`; `zorro_request_device()` / `zorro_release_device()` wrap `request_mem_region` / `release_mem_region`.
- Driver-data integration: `zorro_get_drvdata()` / `zorro_set_drvdata()` are thin wrappers over the generic device helpers.
- Architecture dependencies: includes UAPI Zorro definitions plus `<asm/zorro.h>`, so this header is architecture/bus specific rather than generic driver-core code.
- Risks: some data is explicitly temporary (`zorro_dev_init` only until `initmem` is freed). The remove callback may be NULL for non-hotplug drivers. Resource management is manual; drivers must pair request/release correctly.
- Study notes: this header shows a classic Linux bus wrapper pattern: architecture-specific enumeration feeding into generic `struct device` / `struct device_driver` integration.

## `sources/bpf-next/include/linux/zsmalloc.h`
- Purpose: public API for `zsmalloc`, a compressed-memory-oriented allocator returning opaque handles instead of stable direct pointers.
- Important symbols: opaque `struct zs_pool`; `zs_create_pool()` / `zs_destroy_pool()` manage allocator instances; `zs_malloc()` returns an `unsigned long` handle and `zs_free()` frees it; `struct zs_pool_stats` currently exposes `pages_compacted`.
- Data access API: `zs_obj_read_begin()` / `zs_obj_read_end()` bracket reads through a temporary mapping or local copy; `zs_obj_read_sg_begin()` / `_end()` support scatterlist-backed reads; `zs_obj_write()` writes object contents.
- Maintenance/query API: `zs_huge_class_size()`, `zs_get_total_pages()`, `zs_compact()`, `zs_lookup_class_index()`, and `zs_pool_stats()`.
- Integration role: suited for subsystems like compressed caches where relocation/compaction matter, hence handle-based access and exported `zsmalloc_mops` movable-operations hook.
- Dependencies: only minimal type declarations here plus forward declaration of `scatterlist`; actual implementation details are hidden.
- Risks: the handle API implies object addresses are not stable. Callers must respect the begin/end read protocol and not retain transient mappings. NUMA placement is visible in `zs_malloc(..., nid)`, so wrong node choice can matter for performance.
- Study notes: unlike slab/kmalloc-style APIs, this allocator is explicitly compaction-friendly and indirection-heavy. Read code using it with “handle lifecycle” and “temporary access window” in mind.

## `sources/bpf-next/include/linux/zstd.h`
- Purpose: kernel wrapper API around upstream zstd, exposing only the subset of compression/decompression features the kernel currently needs.
- Important symbols: helper functions (`zstd_compress_bound`, `zstd_is_error`, `zstd_get_error_code`, `zstd_get_error_name`, compression-level queries); typedef re-exports for upstream types such as `zstd_custom_mem`, `zstd_parameters`, `zstd_cctx`, `zstd_dctx`, `zstd_cdict`, `zstd_ddict`, `zstd_cstream`, `zstd_dstream`, `zstd_in_buffer`, `zstd_out_buffer`, `zstd_frame_header`, and `zstd_sequence`.
- Single-pass APIs: workspace-bound queries plus `zstd_init_cctx()`/`zstd_compress_cctx()` for compression and `zstd_init_dctx()`/`zstd_decompress_dctx()` for decompression. Advanced allocation-based context/dictionary constructors are also exported.
- Streaming APIs: workspace-bound queries and init/reset/compress/flush/end for compression; init/reset/decompress for decompression. The API heavily emphasizes caller-managed workspace sizing rather than internal allocation.
- Dictionary and frame inspection support: by-reference CDict/DDict creation, `zstd_find_frame_compressed_size()`, `zstd_get_frame_header()`, and optional block-level external sequence producer integration.
- Dependencies/integration: built on `linux/zstd_errors.h` and `linux/zstd_lib.h`; the wrapper exists because upstream symbols are not directly exported to kernel users.
- Risks: many APIs return `size_t` that may encode errors, so callers must consistently use `zstd_is_error()`. Several by-reference dictionary constructors require the underlying dictionary buffer to outlive the dict object. Workspace-bound functions are lower bounds, so mismatched parameter/workspace combinations will fail at init or runtime.
- Study notes: there are two usage styles here: emplaced-workspace contexts and allocator-backed advanced contexts. When auditing callers, verify which lifetime model they use and whether they honor the specific bound function matching their feature set (especially ext-sequence-producer variants).

## `sources/bpf-next/include/linux/zstd_errors.h`
- Purpose: exposes stable-ish zstd error enums and string conversion for the kernel zstd wrapper.
- Important symbols: `ZSTD_ErrorCode` enum with named failures spanning format issues, parameter validation, memory/workspace sizing, buffer sizing, no-forward-progress, and several newer unstable codes above 100; `ZSTD_getErrorString()` maps enum to text.
- Visibility/configuration: `ZSTDERRORLIB_VISIBLE`, `ZSTDERRORLIB_HIDDEN`, and `ZSTDERRORLIB_API` handle symbol visibility, with GCC visibility attributes when available.
- Integration role: consumed by `linux/zstd.h`, which aliases `ZSTD_ErrorCode` to `zstd_error_code` and uses the error taxonomy in its helper API.
- Risks: the comments explicitly say only values below 100 are considered stable and older library versions may not pin values the same way. Code should prefer symbolic enums and `zstd_is_error()` over hard-coded integers.
- Study notes: this file is mostly ABI documentation. The strongest signal is that zstd error handling is intended to be symbolic and wrapper-driven, not numeric-comparison driven.
