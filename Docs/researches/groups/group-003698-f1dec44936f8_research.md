## `sources/bpf-next/fs/xfs/scrub/rtsummary_repair.c`
- Purpose: rebuild the realtime summary file into a hidden tempfile, then atomically swap it into place.
- Important symbols: `xrep_setup_rtsummary` creates the tempfile and reserves blocks using `m_rsumblocks + 2 * xfs_bmbt_calc_size(...)`; `xrep_rtsummary_prep_buf` copies summary words into each output buffer and installs rtgroup-aware headers/buffer ops; `xrep_rtsummary` drives prealloc, copy-in, exchange, cache reset, and old-block reap.
- Dependencies: tempfile helpers (`xrep_tempfile_*`), exchange helpers (`xrep_tempexch_*`), extent reap (`xrep_reap_ifork`), realtime summary helpers (`xfsum_copyout`, `xfs_rsumblock_infoptr`), rtgroup feature checks.
- Integration role: this is the `repair` implementation for `XFS_SCRUB_TYPE_RTSUM` selected from `scrub.c`.
- Risks: repair is hard-gated on `rmapbt` and `exchange_range`; reservation is only an estimate because the replacement extent layout is unknown up front; temp inode locking is polled with `delay(1)` while the live rtsummary inode stays locked; the function silently exits if scrub’s bitmap-block count disagrees with the mounted superblock.
- Study notes: after swap it clears the in-core summary cache and overwrites `mp->m_rsumlevels` / `mp->m_rsumblocks`, so this file updates both on-disk and runtime summary state.

## `sources/bpf-next/fs/xfs/scrub/scrub.c`
- Purpose: main online scrub/repair dispatcher, ioctl entrypoint, retry loop, and teardown path.
- Important symbols: `meta_scrub_ops[]` is the central type-to-handler table; `xchk_validate_inputs` enforces ioctl semantics and feature gating; `xfs_scrub_metadata` runs setup, scrub, optional repair, retry-on-`-EDEADLOCK` / `-ECHRNG`, health updates, stats, and teardown; `xfs_ioc_scrub_metadata` and `xfs_ioc_scrubv_metadata` are the user-facing ioctl paths.
- Dependencies: nearly every scrub subsystem, especially `repair.h`, `health.h`, `stats.h`, `tempfile.h`, `orphanage.h`, tracepoints, and mount/inode/transaction helpers.
- Integration role: this is the subsystem front door. Every scrub type ultimately passes through this file’s validation, transaction ownership, retry behavior, and result flag handling.
- Risks: the retry logic preserves state flags across retries, so new handlers must be careful about side effects before returning `-EDEADLOCK` or `-ECHRNG`; vectored scrub barrier semantics depend on earlier vector return codes and output flags; repair support is deferred until corruption is confirmed, which is correct but easy to misread during debugging.
- Study notes: `-EFSCORRUPTED` / `-EFSBADCRC` are translated into `XFS_SCRUB_OFLAG_CORRUPT` with a successful ioctl return, which is a key user/kernel contract here; RTGROUP validation contains a compatibility shim for older userspace that still passes `sm_agno == 0`.

## `sources/bpf-next/fs/xfs/scrub/scrub.h`
- Purpose: shared internal contract for scrub/repair state, operation descriptors, feature flags, relaxation logic, and core prototypes.
- Important symbols: `struct xfs_scrub` is the central context; `struct xchk_meta_ops` defines setup/scrub/repair hooks; `xchk_maybe_relax` and `xchk_should_terminate` implement amortized yielding and fatal-signal exit; `XCHK_*` / `XREP_*` flags partition low bits for scrub state and top bits for repair state.
- Dependencies: many core XFS types plus scheduler/signal primitives used by the inline relax helpers.
- Integration role: almost every file in this subset includes this header; it defines the lifetime model for `sc->buf`, `sc->xfile`, `sc->tempip`, AG/RT cursors, and health masks.
- Risks: `sc->buf` intentionally spans scrub and repair, so ownership mistakes can leak or double-clean; flag misuse can cause hard-to-debug state corruption because both retry behavior and teardown decisions key off these bits.
- Study notes: `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA` stub out scrubber entrypoints to `xchk_nothing`, which keeps call sites simple and moves feature gating into this header.

## `sources/bpf-next/fs/xfs/scrub/stats.c`
- Purpose: collect per-scrub-type runtime/counter statistics and expose them through debugfs for both global and per-mount views.
- Important symbols: `struct xchk_scrub_stats` stores counters and timings; `name_map[]` maps scrub types to exported names; `xchk_stats_merge_one` translates scrub output flags plus `xchk_stats_run` into counters; `xchk_scrub_stats_read` formats a whole snapshot into text; `xchk_clear_scrub_stats_write` clears stats when written `1`.
- Dependencies: `stats.h`, scrub metadata flags, debugfs helpers, `xfs_debugfs_mkdir`, spinlocks, allocation helpers.
- Integration role: `scrub.c` feeds it after each completed operation; mount setup/teardown can allocate a per-mount stats object alongside the global one.
- Risks: formatting reads counters without per-record snapshot locking, so output is best-effort rather than globally consistent; the buffer-size estimate depends on `offsetof` layout assumptions inside `struct xchk_scrub_stats`.
- Study notes: “clean” means no bits in `XFS_SCRUB_OFLAG_UNCLEAN`; stats are skipped for `-ENOENT` operations in `scrub.c`, so absence of a type in stats does not mean “never requested” in every failure mode.

## `sources/bpf-next/fs/xfs/scrub/stats.h`
- Purpose: config-gated public API for scrub timing/stat accumulation.
- Important symbols: `struct xchk_stats_run` carries scrub/repair elapsed time, retry count, and repair outcome bits; `xchk_stats_now` / `xchk_stats_elapsed_ns` are inline timers when stats are enabled.
- Dependencies: `CONFIG_XFS_ONLINE_SCRUB_STATS` controls whether this becomes a real API or pure no-op macros.
- Integration role: lets the scrub core record timing without hard-wiring the feature into all builds.
- Risks: disabled-build macros erase behavior entirely, so code must not depend on side effects from these helpers.
- Study notes: `xchk_stats_elapsed_ns` forces a minimum of 1ns when the clock granularity is too low, so exported timing data never reports an instantaneous zero-length operation.

## `sources/bpf-next/fs/xfs/scrub/symlink.c`
- Purpose: scrub symbolic link contents, including inline and remote-form symlinks.
- Important symbols: `xchk_setup_symlink` allocates `XFS_SYMLINK_MAXLEN + 1` bytes and asks repair code for reservation if needed; `xchk_symlink` validates inode type, zapped health, size bounds, local-format length, and remote target readability/content length.
- Dependencies: symlink helpers (`xfs_symlink_remote_read`), inode fork accessors, scrub health/error helpers, repair setup hook `xrep_setup_symlink`.
- Integration role: the scrub half of `XFS_SCRUB_TYPE_SYMLINK`; its output flags drive whether `symlink_repair.c` runs.
- Risks: inline symlinks are only checked structurally; remote symlinks depend on `strnlen`, so embedded NULs before `i_disk_size` are treated as corruption; only remote clean symlinks clear the `SYMLINK_ZAPPED` sickness here.
- Study notes: the extra byte in `sc->buf` is strictly for forced NUL termination during validation/repair flows.

## `sources/bpf-next/fs/xfs/scrub/symlink_repair.c`
- Purpose: salvage whatever target bytes are still trustworthy, rebuild a replacement symlink in a hidden temp inode, then swap it into place.
- Important symbols: `xrep_setup_symlink` creates the temp symlink and reserves worst-case blocks; `xrep_symlink_salvage_remote` manually reads remote blocks and accepts partially damaged data if header checks still pass; `xrep_symlink_salvage_inline` copies local-form data unless prior inode repair already zapped it; `xrep_symlink_rebuild` writes the new target to the temp inode, commits, re-locks, and swaps; `xrep_symlink_swap` uses a local/local fast path or full tempexch path; `xrep_symlink_reset_fork` reaps old remote blocks from the temp inode and restores its dummy target.
- Dependencies: tempfile helpers, tempexch helpers, bmap/exchrange/defer APIs, symlink remote-format helpers, scrub health and trace helpers.
- Integration role: repair handler for `XFS_SCRUB_TYPE_SYMLINK`.
- Risks: salvage intentionally accepts some verifier failures if magic/header still look usable; the repair drops the target inode’s `ILOCK` while constructing temp contents, so concurrent `readlink()` can still see old corrupt data until the final swap; repair is unavailable without both `rmapbt` and `exchange_range`.
- Study notes: `DUMMY_TARGET` is deliberately longer than `NAME_MAX`, so unrecoverable symlinks become visibly broken instead of accidentally resolving to a real path.

## `sources/bpf-next/fs/xfs/scrub/tempexch.h`
- Purpose: small declaration header for tempfile content exchange support used by online repair.
- Important symbols: `struct xrep_tempexch` wraps `struct xfs_exchmaps_req`; exported helpers are `xrep_tempexch_trans_reserve`, `xrep_tempexch_trans_alloc`, and `xrep_tempexch_contents`.
- Dependencies: only available under `CONFIG_XFS_ONLINE_REPAIR`.
- Integration role: shared glue between per-object repair code and the lower-level mapping exchange implementation in `tempfile.c`.
- Risks: there are no fallback stubs here, so callers must already be repair-config-aware.
- Study notes: the abstraction is intentionally thin; almost all policy still lives in `tempfile.c`.

## `sources/bpf-next/fs/xfs/scrub/tempfile.c`
- Purpose: lifecycle and locking for hidden repair temp inodes, plus the shared machinery to preallocate, populate, and atomically exchange rebuilt metadata contents.
- Important symbols: `xrep_tempfile_create` builds a root-owned `TMPFILE|UNLINKABLE` inode, marks it private, optionally seeds directories/symlinks, and puts it on the unlinked list; `xrep_tempfile_adjust_directory_tree` / `xrep_tempfile_remove_metadir` retag temp inodes when repairing metadata-tree files; lock helpers manage temp inode `IOLOCK`/`ILOCK`; `xrep_tempfile_prealloc`, `xrep_tempfile_copyin`, `xrep_tempfile_set_isize`, and `xrep_tempfile_roll_trans` manage the rebuilt payload; `xrep_tempexch_*` functions prepare requests, estimate resources, reserve quota, allocate/extend transactions, and perform `xfs_exchange_mappings`; `xrep_tempfile_copyout_local` is the shortform fast path; `xrep_is_tempfile` detects these hidden inodes.
- Dependencies: inode create/quota/bmap/exchange/defer/metadir infrastructure, scrub transaction helpers, tracepoints, xfile-backed buffer staging.
- Integration role: common repair substrate used by file-backed metadata rebuilders such as symlink and realtime summary repair.
- Risks: lock ordering is subtle and explicitly uses trylock/polling to avoid deadlock complaints; tempfiles are unlink-on-drop objects, so callers must complete the exchange atomically before releasing them; quota reservation for exchange is deliberately conservative and easy to regress if exchange accounting changes.
- Study notes: `xrep_tempexch_estimate` handles four local/extents-format combinations because exchmaps itself only works on mapped forks; `xrep_tempfile_copyin` flushes delwri buffers every 512KiB to bound dirty metadata accumulation.

## `sources/bpf-next/fs/xfs/scrub/tempfile.h`
- Purpose: exported API and config stubs for tempfile-based repair helpers.
- Important symbols: declarations for create/release, metadir adjustment, temp inode locking, prealloc/copyin/set-isize/roll, local copyout, and `xrep_is_tempfile`.
- Dependencies: real APIs exist only under `CONFIG_XFS_ONLINE_REPAIR`; otherwise a very small stub surface is provided.
- Integration role: keeps repair callers decoupled from the implementation details in `tempfile.c`.
- Risks: the non-repair stub set is intentionally incomplete, so only code already guarded by repair config should call most helpers.
- Study notes: the only explicit non-repair behavioral stub here is `xrep_tempfile_iolock_both`, which degrades to locking just the scrub target.

## `sources/bpf-next/fs/xfs/scrub/trace.c`
- Purpose: tracepoint compilation unit plus a helper for converting btree cursor state into filesystem block numbers.
- Important symbols: `xchk_btree_cur_fsbno` derives the current fsblock from a cursor level buffer or, for inode btrees rooted in inode forks, from the inode number itself; `CREATE_TRACE_POINTS` pulls in the generated tracepoint bodies from `trace.h`.
- Dependencies: `trace.h` and a broad set of XFS type headers used by tracepoint field definitions.
- Integration role: isolates the one C helper needed by many trace events and provides the compilation anchor for the tracepoint machinery.
- Risks: minimal logic here, but changes to cursor invariants can break event decoding if this helper stops matching trace assumptions.
- Study notes: actual observability surface is almost entirely in `trace.h`; this file mainly exists to instantiate it.

## `sources/bpf-next/fs/xfs/scrub/trace.h`
- Purpose: full tracepoint catalog for XFS scrub, repair, xfile-backed containers, and related live-update flows.
- Important symbols: enum export tables (`TRACE_DEFINE_ENUM`), string tables for scrub types/flags/state, event classes for scrub lifecycle/errors, scrubv activity, btree walking, xfile/xfarray usage, and a large repair-only block covering tempfiles, reaping, symlink salvage, rtbitmap repair, directory repair, etc.
- Dependencies: Linux tracepoint framework and a large set of XFS enums/types; also depends on `xchk_btree_cur_fsbno` from `trace.c`.
- Integration role: main observability/debugging interface for this subsystem, especially valuable because scrub/repair control flow is lock-heavy and retry-heavy.
- Risks: the header explicitly says these tracepoints are not a stable kernel ABI; the macro volume and type coupling make maintenance brittle if structs or enum names drift.
- Study notes: this file conceptually mirrors handler coverage in `scrub.c`; when adding a scrub type or repair path, there is often a matching tracepoint table update here.

## `sources/bpf-next/fs/xfs/scrub/xfarray.c`
- Purpose: fixed-size pageable record array built on `xfile`, with sparse-slot support and an optimized external sort.
- Important symbols: storage ops `xfarray_create`, `xfarray_load`, `xfarray_store`, `xfarray_unset`, `xfarray_store_anywhere`, `xfarray_load_next`, `xfarray_truncate`; sparse iteration core `xfarray_find_data` uses `SEEK_DATA` to avoid instantiating holes; sort path uses `xfarray_sortinfo_alloc`, `xfarray_isort`, `xfarray_foliosort`, median-of-nine `xfarray_qsort_pivot`, folio-aware scanning, and stack-based `xfarray_sort`.
- Dependencies: `xfile`, `scrub.h` relaxation helpers, kernel `sort()`, folio APIs, tracepoints.
- Integration role: generic backing container for large repair working sets where pinned kernel memory would be too expensive.
- Risks: all-zero records are reserved as “unset”, so callers cannot store a genuine zero record; sort logic is intricate and sensitive to record/page-boundary assumptions; array length is capped indirectly by `MAX_LFS_FILESIZE` and explicitly by `QSORT_MAX_RECS`.
- Study notes: the sort combines three optimizations worth remembering: in-folio direct sort, scratchpad heapsort for small ranges, and explicit-stack quicksort for larger ranges; `XFARRAY_SORT_KILLABLE` sets `relax.interruptible = false`, which is worth double-checking against the comment if behavior matters.

## `sources/bpf-next/fs/xfs/scrub/xfarray.h`
- Purpose: public API and structure definitions for `xfarray` plus sort metadata/tunables.
- Important symbols: `struct xfarray` fields (`nr`, `max_nr`, `unset_slots`, `obj_size`, `obj_size_log`); cursor helpers and iteration macros; `xfarray_load_sparse`, `xfarray_append`, `xfarray_iter`; sort constants `XFARRAY_ISORT_NR` and `XFARRAY_QSORT_PIVOT_NR`; `struct xfarray_sortinfo` including its documented trailing-memory layout.
- Dependencies: `xchk_relax` from scrub core and `cmp_func_t` for sort callbacks.
- Integration role: exposes the fixed-record storage abstraction to the rest of scrub/repair without exposing `xfile` internals everywhere.
- Risks: the trailing scratch-layout contract in `struct xfarray_sortinfo` is comment-defined and tightly coupled to `xfarray.c`; callers must remember that cursor initialization is `0`, not a negative sentinel.
- Study notes: the API intentionally separates dense direct loads from sparse iteration, because sparse arrays may contain holes that should be skipped rather than materialized.

## `sources/bpf-next/fs/xfs/scrub/xfblob.c`
- Purpose: variable-length blob storage on top of `xfile`, returning opaque cookies for later retrieval.
- Important symbols: `struct xb_key` stores magic, payload size, and self-offset; `xfblob_create` initializes backing storage and starts allocation at `PAGE_SIZE`; `xfblob_store` appends header plus payload and returns the cookie; `xfblob_load` validates the header before loading; `xfblob_free` discards the header+payload range; `xfblob_truncate` resets storage.
- Dependencies: `xfile` load/store/discard/bytes helpers.
- Integration role: companion to `xfarray` for repair flows that need pageable variable-sized data instead of fixed records.
- Risks: free is sparse discard only, not compaction or reuse; cookie validation is structural but still assumes the xfile contents are intact; the store error path discards only the header region, so it assumes failed payload writes do not require broader cleanup.
- Study notes: starting cookies at `PAGE_SIZE` avoids low offsets and makes “uninitialized/zero” cookies less likely to look valid.

## `sources/bpf-next/fs/xfs/scrub/xfblob.h`
- Purpose: exported API for blob storage and convenience wrappers for `struct xfs_name`.
- Important symbols: `struct xfblob`, `xfblob_cookie`, CRUD-style blob functions, `xfblob_bytes`, `xfblob_truncate`, plus `xfblob_storename` / `xfblob_loadname`.
- Dependencies: `xfs_name` consumers can use the helper wrappers without directly handling blob byte payloads.
- Integration role: lightweight public surface over `xfblob.c` for variable-length scratch data in scrub/repair code.
- Risks: `xfblob_loadname` trusts the caller-provided `size` and then sets `xname->len = size`; real size mismatch protection only comes from `xfblob_load`.
- Study notes: this header is intentionally tiny because all storage policy lives in `xfblob.c`; the wrappers mainly remove boilerplate around name payload handling.
