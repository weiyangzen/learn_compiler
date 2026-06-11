## `sources/bpf-next/fs/ntfs/attrib.c`
- Purpose: core NTFS attribute engine. It handles attribute lookup across MFT records and attribute lists, runlist mapping, resident/non-resident conversion, size changes, allocation/deallocation, metadata updates, range punching/collapse/insert, fallocate, and whole-attribute reads.
- Important symbols/configuration: `AT_UNNAMED`, `NTFS_ATTR_READALL_MAX_SIZE`, `struct ntfs_attr_search_ctx` flows, runlist helpers (`ntfs_map_runlist_nolock()`, `ntfs_attr_find_vcn_nolock()`, `ntfs_attr_map_whole_runlist()`), lookup helpers (`ntfs_attr_find()`, `ntfs_external_attr_find()`, `ntfs_attr_lookup()`), size/residency helpers (`ntfs_attr_record_resize()`, `ntfs_resident_attr_value_resize()`, `ntfs_attr_make_non_resident()`, `ntfs_attr_make_resident()`), mapping-pair writer `ntfs_attr_update_mapping_pairs()`, and lifecycle entry points such as `ntfs_attr_open()`, `ntfs_attr_add()`, `ntfs_attr_rm()`, `ntfs_attr_truncate()`, `ntfs_attr_fallocate()`.
- Dependencies: relies heavily on MFT mapping APIs (`map_mft_record()`, `map_extent_mft_record()`), runlist/mapping-pair code, cluster allocator/free paths, attribute-list maintenance, inode/page-cache I/O helpers, and NTFS metadata/type definitions from `ntfs.h`, `mft.h`, `attrlist.h`, `lcnalloc.h`, `iomap.h`.
- Integration role: this is the main policy layer between on-disk NTFS attribute records and in-memory inode state. Higher-level file operations depend on it to locate data, resize streams, update allocation metadata, and keep base/extent records plus `$ATTRIBUTE_LIST` synchronized.
- Risks: extremely stateful search-context restore logic; many error paths intentionally degrade to `-EIO`; metadata mutation often happens before all follow-up work completes, so rollback quality matters; mapping-pair updates can force extent creation/removal and attribute relocation; some functions return mixed conventions (e.g. offsets vs negative errno), which increases call-site fragility.
- Study notes: trace three hot paths first: `ntfs_attr_lookup()` for metadata discovery, `ntfs_attr_update_mapping_pairs()` for on-disk allocation encoding, and `ntfs_resident_attr_resize()/ntfs_non_resident_attr_expand()/..._shrink()` for size transitions. The code assumes strong invariants around `lowest_vcn`/`highest_vcn`, runlist lock state, and base-vs-extent context ownership.

## `sources/bpf-next/fs/ntfs/attrib.h`
- Purpose: public interface for NTFS attribute handling and the attribute search context definition.
- Important symbols/configuration: `struct ntfs_attr_search_ctx` tracks current MFT record, attribute pointer, enumeration state, current attribute-list entry, and optional base-record context. `HOLES_NO`/`HOLES_OK` control expansion behavior. `ntfs_attr_size()` abstracts resident vs non-resident payload size. `ntfs_attrs_walk()` is a convenience enumerator built on `ntfs_attr_lookup(AT_UNUSED, ...)`.
- Dependencies: includes `ntfs.h` and `dir.h`, and exposes types such as `struct mft_record`, `struct attr_record`, `struct runlist_element`, and `struct ntfs_inode`.
- Integration role: central API surface for the rest of the NTFS driver; nearly every attribute or extent manipulation path should pass through these declarations.
- Risks: the search context is pointer-rich and mutable; callers must understand when `ctx->mrec`/`ctx->attr` can change after helper calls. Several functions require external lock discipline that is only documented here, not enforced by types.
- Study notes: read this header before `attrib.c`; it explains the contract for context reuse and the split between lookup, mapping, resizing, and removal helpers.

## `sources/bpf-next/fs/ntfs/attrlist.c`
- Purpose: manages the `$ATTRIBUTE_LIST` stream that indexes attributes/extents spanning multiple MFT records.
- Important symbols/configuration: `ntfs_attrlist_need()` checks whether any list entry points outside the base record; `ntfs_attrlist_update()` resizes and rewrites the on-disk attribute-list attribute from `base_ni->attr_list`; `ntfs_attrlist_entry_add()` inserts a sorted entry for a new attribute/extent; `ntfs_attrlist_entry_rm()` removes one entry and rewrites the list.
- Dependencies: depends on attribute open/lookup/truncate/write helpers from `attrib.c`, MFT mapping, and `struct attr_list_entry` layout rules from included NTFS headers.
- Integration role: supports attribute relocation and extent creation performed by `attrib.c`; without this file, multi-record attributes cannot remain discoverable.
- Risks: entire attribute list is rebuilt in memory for insert/remove, so corruption or allocation failures during rewrite can strand state; ordering is driven by `ntfs_attr_lookup()` semantics, so lookup correctness directly affects list ordering; update path special-cases `FILE_MFT` with retry logic, showing tight coupling to filesystem-critical metadata.
- Study notes: focus on how `base_ni->attr_list` is treated as the canonical in-memory image and `ntfs_attrlist_update()` as the persistence step. This file is small but sits on critical metadata integrity boundaries.

## `sources/bpf-next/fs/ntfs/attrlist.h`
- Purpose: exports the attribute-list maintenance API.
- Important symbols/configuration: declarations for `ntfs_attrlist_need()`, `ntfs_attrlist_entry_add()`, `ntfs_attrlist_entry_rm()`, and `ntfs_attrlist_update()`.
- Dependencies: includes `attrib.h`, so consumers get both attribute-list and attribute-search types together.
- Integration role: thin boundary that lets attribute management code update `$ATTRIBUTE_LIST` without duplicating structure knowledge.
- Risks: minimal by itself; the real complexity is hidden behind functions that mutate both in-memory list buffers and on-disk metadata.
- Study notes: use this with `attrlist.c` and the attribute-list branches in `attrib.c`; the exported surface is intentionally small.

## `sources/bpf-next/fs/ntfs/bdev-io.c`
- Purpose: low-level block-device read/write helpers for direct NTFS metadata or raw device access.
- Important symbols/configuration: `ntfs_bdev_read()` reads synchronously from a `block_device`, using `bdev_rw_virt()` for non-vmalloc buffers and BIO chaining for vmalloc buffers; `ntfs_bdev_write()` updates the block device via its page-cache mapping, page by page/folio by folio.
- Dependencies: Linux block layer (`bio_alloc`, `submit_bio_wait`, `bdev_rw_virt`), folio/page-cache APIs, and NTFS logging via `ntfs_error()`.
- Integration role: provides raw I/O primitives that bypass normal file-stream abstraction when the driver needs direct block-device access.
- Risks: read path enforces sector alignment only on `start`, not obviously on `size`; `op` mixes request op and flags in one variable and later compares `op == REQ_OP_READ`, so vmalloc cache invalidation looks easy to miss on the shown code path; write path marks folios dirty but does not itself force writeback.
- Study notes: compare this with normal attribute I/O paths. This file is about block-device plumbing, not NTFS format rules.

## `sources/bpf-next/fs/ntfs/bitmap.c`
- Purpose: bitmap manipulation for NTFS allocation maps, plus filesystem trim/discard support.
- Important symbols/configuration: `ntfs_trim_fs()` scans the cluster bitmap for zero-bit ranges and issues `blkdev_issue_discard()` on discard-aligned free extents; `__ntfs_bitmap_set_bits_in_run()` sets or clears arbitrary bit runs across folios and includes rollback-on-failure support.
- Dependencies: Linux bitops, block discard interfaces, folio/page-cache APIs, and NTFS helpers such as `ntfs_get_locked_folio()` and `ntfs_set_lcn_empty_bits()`.
- Integration role: the allocator and free-space accounting depend on this code to reflect cluster usage correctly, and discard support depends on accurate bitmap reads.
- Risks: partial-update rollback is best-effort only; if rollback fails the volume is marked inconsistent. The code mutates bitmap pages manually across page boundaries, so off-by-one mistakes would be high impact. `ntfs_trim_fs()` assumes bitmap interpretation matches free-cluster semantics exactly.
- Study notes: pay attention to units: bit index = cluster index, folio index = `(bit >> (3 + PAGE_SHIFT))`. The `FILE_Bitmap` special-case hooks update in-memory free-space summaries alongside on-disk bits.

## `sources/bpf-next/fs/ntfs/bitmap.h`
- Purpose: public API for bitmap operations.
- Important symbols/configuration: exports `ntfs_trim_fs()` and the internal worker `__ntfs_bitmap_set_bits_in_run()`, then wraps it with convenience inlines: `ntfs_bitmap_set_bits_in_run()`, `ntfs_bitmap_set_run()`, `ntfs_bitmap_clear_run()`, `ntfs_bitmap_set_bit()`, and `ntfs_bitmap_clear_bit()`.
- Dependencies: includes `<linux/fs.h>` and `volume.h`.
- Integration role: gives allocation and metadata code compact helpers for manipulating cluster/allocation bitmaps.
- Risks: wrappers hide that the underlying implementation can dirty multiple folios and may perform rollback; callers still need to treat failures as metadata-critical.
- Study notes: the API is intentionally narrow and bit-centric; the complexity lives in `bitmap.c`.

## `sources/bpf-next/fs/ntfs/collate.c`
- Purpose: implements NTFS collation rules used for ordered comparisons in indexes and attribute lookup logic.
- Important symbols/configuration: rule-specific comparators for binary blobs, single `le32`, arrays of `le32`, and file names; dispatcher `ntfs_collate()` switches on on-disk collation rule values like `COLLATION_BINARY`, `COLLATION_FILE_NAME`, `COLLATION_NTOFS_ULONG`, and `COLLATION_NTOFS_ULONGS`.
- Dependencies: volume upcase table and filename comparison helpers (`ntfs_file_compare_values()`), plus `cmp_int()` and endian helpers.
- Integration role: used wherever NTFS requires on-disk ordering semantics rather than plain C comparisons, especially for names and indexed records.
- Risks: length validation is uneven by rule; some failures log and return `-EINVAL`, others return `-1/0/1` ordering values, so callers must know the contract. Name collation is explicitly two-stage: ignore-case first, then case-sensitive tie-break.
- Study notes: this file is small but format-critical. Its behavior must match Windows/NTFS ordering expectations for metadata structures to remain searchable.

## `sources/bpf-next/fs/ntfs/collate.h`
- Purpose: declaration header for collation support and supported-rule probing.
- Important symbols/configuration: `ntfs_is_collation_rule_supported()` filters allowed rule constants and value ranges; `ntfs_collate()` is the exported comparator.
- Dependencies: includes `volume.h` for NTFS types and constants.
- Integration role: lets callers validate a rule before attempting to use `ntfs_collate()`.
- Risks: support check is whitelist-based and tied to specific numeric ranges; any new on-disk rule would need explicit addition here.
- Study notes: the support helper complements, but does not replace, the runtime switch in `collate.c`.

## `sources/bpf-next/fs/ntfs/compress.c`
- Purpose: NTFS compressed-attribute implementation, covering decompression for reads, compression for writes, compression-block I/O, and temporary compression-buffer management.
- Important symbols/configuration: compression constants (`NTFS_SB_SIZE`, `NTFS_SB_IS_COMPRESSED`, `NTFS_MAX_CB_SIZE`), global `ntfs_compression_buffer` protected by `ntfs_cb_lock`, buffer lifecycle (`allocate_compression_buffers()`, `free_compression_buffers()`), decompressor `ntfs_decompress()`, read path `ntfs_read_compressed_block()`, LZ-style match finder/compressor (`struct compress_context`, `ntfs_best_match()`, `ntfs_skip_position()`, `ntfs_compress_block()`), compressed block writer `ntfs_write_cb()`, and public write path `ntfs_compress_write()`.
- Dependencies: tight coupling with attribute/runlist code, cluster allocation/free, page cache, block-device page reads, and NTFS compressed-size/block-size metadata from `ntfs_inode`.
- Integration role: translates between NTFS compression-block layout on disk and normal page-cache contents for compressed unnamed data streams; write path rewrites whole compression blocks and updates runlists/mapping pairs.
- Risks: very high complexity. Read path manually coordinates page locking, runlist mapping, raw block reads, decompression, and page finalization. Write path may punch a whole block, reallocate clusters, recompress, and rewrite mapping pairs. Global decompression buffer serializes work and increases contention. Many failures log but continue with partial cleanup strategies.
- Study notes: start with the data model: NTFS compression works in 4 KiB sub-blocks inside larger compression blocks (`block_clusters`/`block_size`). Then read `ntfs_read_compressed_block()` for read-side flow and `ntfs_write_cb()` for write-side replacement semantics. The compressor is optimized around hash chains, lazy matching, and 16-bit phrase tokens.

## `sources/bpf-next/fs/ntfs/debug.c`
- Purpose: logging and debug dump support for the NTFS driver.
- Important symbols/configuration: `__ntfs_warning()` and `__ntfs_error()` prepend function/device context and use ratelimited logging unless `DEBUG` is enabled; `__ntfs_error()` additionally calls `ntfs_handle_error(sb)`. Under `DEBUG`, `debug_msgs` gates `__ntfs_debug()` and `ntfs_debug_dump_runlist()`.
- Dependencies: kernel printk/va_format infrastructure and `runlist.h` for debug dumping.
- Integration role: common diagnostics layer used throughout the NTFS code; error logging doubles as an error-handling hook trigger.
- Risks: because `__ntfs_error()` invokes `ntfs_handle_error()`, logging an error is not purely observational; it may have filesystem-state consequences. Debug dump helpers assume caller-supplied synchronization.
- Study notes: when following control flow, distinguish `ntfs_debug()` noise from `ntfs_error()` sites, since the latter can escalate mount/volume error handling.

## `sources/bpf-next/fs/ntfs/debug.h`
- Purpose: macros and declarations for NTFS logging.
- Important symbols/configuration: `ntfs_debug()` compiles to `__ntfs_debug()` only under `DEBUG`, otherwise to a dead `no_printk()` branch; `ntfs_warning()` and `ntfs_error()` capture `__func__`; `ntfs_debug_dump_runlist()` is enabled only in debug builds; `ntfs_handle_error()` is declared for error escalation.
- Dependencies: includes `<linux/fs.h>` and `runlist.h`.
- Integration role: lightweight front door that standardizes logging call sites across the driver.
- Risks: debug behavior differs materially by build mode, so troubleshooting output and runtime side effects are configuration-sensitive.
- Study notes: this header explains why most code uses macros rather than calling the logging functions directly, and why non-`DEBUG` builds keep debug call sites type-checked without emitting logs.
