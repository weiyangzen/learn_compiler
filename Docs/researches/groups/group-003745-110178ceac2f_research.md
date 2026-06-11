## `sources/bpf-next/include/linux/bitmap.h`
Purpose: core kernel bitmap API over `unsigned long[]`, with generic declarations plus many `static inline` fast paths for compile-time-small bitmaps.

Important symbols/configuration: allocation APIs (`bitmap_alloc*`, `devm_bitmap_*`), word-mask helpers (`BITMAP_FIRST_WORD_MASK`, `BITMAP_LAST_WORD_MASK`, `bitmap_size()`), optimized mutators/query ops (`bitmap_zero/fill/copy/and/or/xor/...`), region helpers (`bitmap_find_next_zero_area*`, `bitmap_*_region`), format conversion (`bitmap_from_arr32/64`, `bitmap_to_arr32/64`, `BITMAP_FROM_U64`), and bitfield accessors (`bitmap_read/write`, `bitmap_get_value8/set_value8`). Optimization hinges on `small_const_nbits()`, `__builtin_constant_p()`, alignment checks, endianness, and `BITS_PER_LONG`.

Dependencies: builds on `linux/bitops.h`, `linux/bits.h` via macros such as `GENMASK`, `BIT_WORD`, `hweight_long`, `find_next_bit`, plus `string.h` for `memcpy/memset` and architecture bitops from lower layers.

Integration role: this is the shared bitset abstraction used across scheduler, cpumasks, storage metadata, and allocators. It bridges architecture-neutral callers to either fully inlined single-word code or out-of-line `lib/bitmap.c` implementations.

Risks: semantics differ between “logical nbits” and whole-word backing storage; `bitmap_zero/fill()` intentionally touch tail bits to word boundary, so callers needing strict tail clearing must use `bitmap_copy_clear_tail`, `bitmap_clear`, or masks. Cross-width conversion paths are architecture-sensitive; comments highlight 64-bit array casts that can otherwise overrun or misorder data on BE/LE combinations. `bitmap_read/write()` only define behavior for `1..BITS_PER_LONG`.

Study notes: useful patterns are “small constant bitmap => single-register code” and “generic fallback => `__bitmap_*`”. `bitmap_scatter/gather` are worth remembering as dense/sparse remapping helpers, and `bitmap_weight_from()` shows a compact partial-range population-count pattern.

## `sources/bpf-next/include/linux/bitops.h`
Purpose: common bit-operations façade that normalizes architecture-specific and generic bitops, plus helper math around bit counts, rotates, parity, and sign extension.

Important symbols/configuration: sizing macros (`BITS_TO_LONGS/U64/U32/BYTES`, `BYTES_TO_BITS`), `bitop()` wrapper that selects generic C implementations when arguments are compile-time constants, exported non-atomic wrappers (`__set_bit`, `__clear_bit`, `test_bit`, etc.), compile-time prototype checks (`__check_bitop_pr`), population count dispatch via `hweight_long()`, rotate helpers (`rol*`/`ror*`), `sign_extend32/64()`, `fns()`, pointer-bit helpers (`__ptr_*`), and kernel-only atomic-mask helpers (`set_mask_bits`, `bit_clear_unless`).

Dependencies: pulls in `linux/bits.h`, `linux/typecheck.h`, generic non-atomic asm-generic bitops, then architecture overrides from `asm/bitops.h`.

Integration role: central compatibility layer for all kernel code manipulating bitfields/bitmaps; the `bitop()` macro is specifically designed to preserve constant-foldability despite arch inline asm implementations.

Risks: the API mixes atomic and non-atomic naming conventions; the underscored versions here are explicitly non-atomic wrappers, so misuse in concurrent contexts is a correctness risk. `bitop()` relies on compile-time knowledge of both bit index and pointed value; subtle optimizer differences can affect whether constant folding happens.

Study notes: this file is mostly about performance portability. The static assertions are important: they force arch, generic, and const-optimized signatures to stay compatible.

## `sources/bpf-next/include/linux/bitrev.h`
Purpose: bit-reversal helpers for 8/16/32-bit values, with optional architecture overrides and constant-expression macros.

Important symbols/configuration: arch substitution via `CONFIG_HAVE_ARCH_BITREVERSE`, fallback lookup table `byte_rev_table[256]`, runtime helpers `__bitrev8/16/32`, mixed helper `__bitrev8x4(x)` (`swab32` + per-byte reversal), and constant macros `__constant_bitrev{8,16,32,8x4}` used by public `bitrev*()` macros through `__builtin_constant_p`.

Dependencies: `linux/types.h`, possible `asm/bitrev.h`, and an implicit `swab32()` provider from broader include graph.

Integration role: reusable low-level primitive for protocol, CRC, codec, or hardware register code that needs reflected bit ordering while still allowing compile-time folding.

Risks: `__bitrev8x4()` semantics are not “reverse all 32 bits”; it reverses bits within each byte after byte swap, so callers need to choose between `bitrev32()` and `bitrev8x4()` carefully. Table-based fallback depends on external definition of `byte_rev_table`.

Study notes: the public macros are a classic kernel pattern: constant inputs use macro algebra, dynamic inputs call inline/runtime helpers.

## `sources/bpf-next/include/linux/bits.h`
Purpose: fundamental bit-mask and typed-bit helper definitions used throughout the kernel.

Important symbols/configuration: index helpers (`BIT_MASK`, `BIT_WORD`, `BIT_ULL_MASK`, `BIT_ULL_WORD`), width constants (`BITS_PER_BYTE`, `BITS_PER_TYPE`), typed contiguous masks (`GENMASK_TYPE`, `GENMASK`, `GENMASK_U*`), and typed single-bit macros (`BIT_TYPE`, `BIT_U8/U16/U32/U64`). In C mode, argument validation uses `BUILD_BUG_ON_ZERO`, `const_true()`, `type_max()`, and shift-overflow diagnostics; asm mode falls back to unchecked `__GENMASK*`.

Dependencies: `vdso/bits.h`, `uapi/linux/bits.h`, then in C mode `build_bug.h`, `compiler.h`, `overflow.h`.

Integration role: baseline macro layer underneath `bitops.h`, `bitmap.h`, block code, and almost any subsystem encoding bitfields.

Risks: these macros intentionally turn invalid masks into build failures or warnings; code that assumes runtime evaluation will not work. Assembly consumers do not get input validation.

Study notes: `GENMASK_TYPE()` is the key abstraction: it enforces ordering and width-fit while remaining constant-expression friendly.

## `sources/bpf-next/include/linux/blk-cgroup.h`
Purpose: block-cgroup interface surface for throttling, congestion, and bio-to-cgroup association.

Important symbols/configuration: gated by `CONFIG_BLK_CGROUP`; when enabled it exposes `blkcg_root_css`, throttling hooks (`blkcg_schedule_throttle`, `blkcg_maybe_throttle_current`), congestion query, online pinning, cgwb list access, and `bio_blkcg_css()`. Always-available functions manage FC app IDs (`blkcg_set_fc_appid`, `blkcg_get_fc_appid`) with `FC_APPID_LEN` fixed at 129.

Dependencies: forward declarations for `bio`, `gendisk`, and cgroup CSS; fallback stubs use `ERR_PTR(-EINVAL)` and `NULL`.

Integration role: adapter between block I/O submission/accounting and cgroup policy code. Headers elsewhere can call into blkcg without pulling full cgroup internals.

Risks: disabled-config stubs silently no-op or return sentinel values, so callers must tolerate both full and stub behavior. `blkcg_root_css` being an `ERR_PTR` in the stub path is notable; it is not `NULL`.

Study notes: this file is intentionally thin; the main thing to track is how config gating preserves call-site simplicity.

## `sources/bpf-next/include/linux/blk-crypto-profile.h`
Purpose: describes per-device inline-encryption capabilities and the driver-facing low-level ops for keyslot/hardware-wrapped-key management.

Important symbols/configuration: `struct blk_crypto_ll_ops` defines callback contracts for `keyslot_program`, `keyslot_evict`, and optional wrapped-key lifecycle methods (`derive_sw_secret`, `import_key`, `generate_key`, `prepare_key`). `struct blk_crypto_profile` combines public capability fields (`max_dun_bytes_supported`, `key_types_supported`, `modes_supported[]`, optional `dev`) with private keyslot-management state (`num_slots`, `lock`, idle-slot lists, key-to-slot hash table, `slots`). Exported helpers initialize, destroy, intersect, update, and query capabilities.

Dependencies: depends on `bio.h` and `blk-crypto.h`; uses device, rwsem, spinlock, waitqueue, hlist/list infrastructure through transitive includes.

Integration role: this is the central metadata object attached to block queues/devices for inline encryption. Storage drivers populate it; block-layer crypto code consumes it to arbitrate key reuse and capability negotiation.

Risks: comments make serialization and runtime PM expectations explicit: all ll_ops may sleep, are lock-serialized, and must not run on suspended devices. Drivers must distinguish “real keyslots” from layered/no-slot devices because callback semantics differ. Wrapped-key support is optional but must be internally consistent with `key_types_supported`.

Study notes: separate “public driver-init fields” from “private block-layer-managed fields”; that split is crucial when reading implementations.

## `sources/bpf-next/include/linux/blk-crypto.h`
Purpose: common block-layer inline-encryption types and submission helpers, including fallback to software crypto when hardware cannot service a bio.

Important symbols/configuration: enums for encryption modes (`BLK_ENCRYPTION_MODE_*`) and key types (`RAW`, `HW_WRAPPED`); size limits (`BLK_CRYPTO_MAX_*`, `BLK_CRYPTO_SW_SECRET_SIZE`); immutable key/config structs (`blk_crypto_config`, `blk_crypto_key`); per-bio context `bio_crypt_ctx`; `CONFIG_BLK_INLINE_ENCRYPTION`-guarded helpers for setting/cloning crypt contexts and preparing/using keys; generic submission path `blk_crypto_submit_bio()` which calls `__blk_crypto_submit_bio()` and falls back to plain `submit_bio()` if already supported or no crypto context.

Dependencies: `linux/minmax.h`, `linux/types.h`, `uapi/linux/blk-crypto.h`, then `blk_types.h` and `blkdev.h`.

Integration role: ABI between filesystems/bio submitters that want encryption and lower block/driver code that may do native inline crypto or crypto-API fallback.

Risks: config-disabled path only provides `bio_has_crypt_ctx()`/`bio_crypt_ctx()` stubs; code must not assume encryption support exists. The comments emphasize immutability and lifetime rules for `blk_crypto_key`; premature free/eviction would be a serious bug. `blk_crypto_submit_bio()` hides potentially complex fallback behavior, including bio cloning and delayed completion.

Study notes: follow the layering: key/config definition here, profile/capabilities in `blk-crypto-profile.h`, queue registration in `blkdev.h`.

## `sources/bpf-next/include/linux/blk-integrity.h`
Purpose: block integrity metadata API for T10 PI / metadata-capable devices, with helpers for request mapping and integrity action selection.

Important symbols/configuration: integrity flags enum (`BLK_INTEGRITY_*`), capability query helpers (`blk_integrity_queue_supports_integrity`, `blk_get_integrity`, `bdev_get_integrity`, `queue_max_integrity_segments`), sizing helpers (`bio_integrity_intervals`, `bio_integrity_bytes`), request predicates (`blk_integrity_rq`, `rq_integrity_vec`), and action selection (`bio_integrity_action()` via `__bio_integrity_action`). Most functionality is gated by `CONFIG_BLK_DEV_INTEGRITY`; stubs return neutral failures otherwise.

Dependencies: `blk-mq.h`, `bio-integrity.h`, `blk-mq-dma.h`, request/block-device types.

Integration role: ties queue limits’ `integrity` descriptor to request preparation, SG/DMA mapping, and user metadata plumbing.

Risks: feature-disabled stubs often return success-like zero values, so callers must reason carefully about whether “0” means unsupported or empty. `bio_integrity_action()` only acts if the disk advertises integrity and the bio lacks its own integrity payload; this subtle gate matters for stacked drivers.

Study notes: `interval_exp - 9` in `bio_integrity_intervals()` reflects conversion from 512-byte sectors to device integrity interval size; that is a useful detail when tracing metadata sizing.

## `sources/bpf-next/include/linux/blk-mq-dma.h`
Purpose: iterator-based DMA mapping interface for blk-mq requests, including peer-to-peer DMA and IOVA-coalesced mappings.

Important symbols/configuration: `blk_map_iter` tracks current bio/bvec position; `blk_dma_iter` carries output DMA address/length, P2P mapping state, status, and internal iterator. Exported iteration entry points are `blk_rq_dma_map_iter_start()` and `_next()`. Inline helpers: `blk_rq_dma_map_coalesce()` detects full coalescing via `dma_use_iova()`, and `blk_rq_dma_unmap()` encapsulates the different teardown rules for bus addresses, IOVA-backed mappings, MMIO/P2P, and devices that do not require unmap.

Dependencies: `blk-mq.h`, `pci-p2pdma.h`, DMA IOVA APIs via transitive headers.

Integration role: low-level bridge between blk-mq request layout and bus/DMA address generation for drivers that want iterative mapping rather than prebuilt SG lists.

Risks: unmap semantics vary materially by `pci_p2pdma_map_type` and `dma_use_iova()`. Callers that manually unmap without checking `blk_rq_dma_unmap()` can double-unmap or leak mappings.

Study notes: this file is small but important when reading modern drivers that bypass classic `blk_rq_map_sg()` paths.

## `sources/bpf-next/include/linux/blk-mq.h`
Purpose: primary blk-mq interface definition: request object layout, hardware/software queue structures, tag sets, driver callback table, queue control APIs, and many request iteration/access helpers.

Important symbols/configuration: `struct request` is the core I/O command object with queue linkage, op/flags, sector/data cursors, bio chain, accounting, crypto/integrity-related fields, scheduler/private unions, and completion hook. `struct blk_mq_hw_ctx` models a hardware dispatch queue; `struct blk_mq_tag_set` describes shared driver queue topology/resources; `struct blk_mq_ops` is the driver callback vtable (`queue_rq`, `commit_rqs`, `init_hctx`, `init_request`, `timeout`, `poll`, etc.). Request flags (`RQF_*`), hardware queue state flags (`BLK_MQ_S_*`), allocation flags (`BLK_MQ_REQ_*`), and many inline helpers (`req_op`, `rq_dma_dir`, list ops, completion batching, PDU conversions, request iterators, sector/byte accessors) define most call-site behavior.

Dependencies: heavy dependency hub over `blkdev.h`, `blk_types.h`, `sbitmap`, `scatterlist`, `srcu`, `rwsem`, scheduler support, crypto/integrity via transitive includes.

Integration role: this is the contract between the generic block layer and blk-mq-capable drivers. Most queue lifetime, dispatch, timeout, completion, mapping, freeze/quiesce, and tag allocation flows are declared here.

Risks: `struct request` comment explicitly warns that layout changes require updates in initialization code elsewhere. Multiple unions reuse memory based on request lifecycle assumptions; misuse of `special_vec`, `hash`, `ipi_list`, or scheduler fields outside their phase is dangerous. Completion batching only applies under strict conditions (`no end_io`, no scheduler tags, no error for non-passthrough). Freeze/quiesce and tagset update APIs imply subtle concurrency rules.

Study notes: read this as three layers: object model (`request`, `hctx`, `tag_set`), driver contract (`blk_mq_ops`), then helper API surface. The inline helpers often encode block-layer invariants more clearly than comments elsewhere.

## `sources/bpf-next/include/linux/blk-pm.h`
Purpose: minimal runtime power-management hooks for block queues.

Important symbols/configuration: under `CONFIG_PM`, exports queue/device lifecycle hooks (`blk_pm_runtime_init`, `blk_pre/post_runtime_suspend`, `blk_pre/post_runtime_resume`). Without PM, only `blk_pm_runtime_init()` is a no-op stub.

Dependencies: forward declarations only.

Integration role: lightweight PM abstraction layer for block core and drivers to coordinate runtime suspend/resume of queues.

Risks: only one stub exists in the non-PM path; callers of the other functions must themselves be config-guarded or linked only when PM is enabled.

Study notes: this header is intentionally narrow; the interesting behavior lives in implementation, not here.

## `sources/bpf-next/include/linux/blk_types.h`
Purpose: foundational block-layer types: `block_device`, `bio`, block status codes, request op/flag encoding, and operation classification helpers.

Important symbols/configuration: sector constants (`SECTOR_SHIFT`, `SECTOR_SIZE`), `struct block_device` with per-device state/flags, `blk_status_t` and enumerated `BLK_STS_*` values, `blk_path_error()` retry classification, `blk_opf_t` encoding, `struct bio` layout, bio flag enum, request opcode enum (`REQ_OP_*`), request flag bits (`REQ_*`), and helpers such as `bio_op()`, `op_is_write/flush/sync/discard/zone_mgmt()`, `op_stat_group()`.

Dependencies: `types.h`, `bvec.h`, `device.h`, `ktime.h`, `rw_hint.h`; forward declarations for bio-related and cgroup types.

Integration role: shared base definitions consumed by `blkdev.h`, `blk-mq.h`, crypto, tracing, and almost all block drivers/filesystems.

Risks: `blk_opf_t` packs op in low 8 bits and flags in upper 24; direct bit-twiddling must respect that encoding. `op_is_sync()` semantics include all reads and flush/FUA, not just explicit `REQ_SYNC`. `bio` contains config-dependent members for cgroup, crypto, and integrity, so layout varies by build.

Study notes: this is the semantic vocabulary of the block layer. Understanding `bio` and `blk_status_t` here makes the rest of the block headers much easier to read.

## `sources/bpf-next/include/linux/blkdev.h`
Purpose: top-level block device core header defining `gendisk`, `request_queue`, queue limits/features, queue/disk helpers, block device operations, plugging, zoned-device helpers, and many user-facing block-core APIs.

Important symbols/configuration: capability/flag enums for disks (`GENHD_FL_*`), integrity checksum IDs, block open modes (`BLK_OPEN_*`), `struct gendisk`, queue feature/flag bitmasks (`BLK_FEAT_*`, `BLK_FLAG_*`), `struct queue_limits`, `struct request_queue`, queue state flags (`QUEUE_FLAG_*`), core helpers for queue flags and zoning, queue-limits transactional update API (`queue_limits_start_update`, commit/cancel), discard/zeroout/secure erase helpers, plugging API (`blk_plug` and callbacks), `struct block_device_operations`, I/O accounting helpers, and atomic-write/zoned/integrity convenience functions.

Dependencies: major aggregation header over `blk_types.h`, `bio.h`, `device.h`, workqueues, timers, RCU, xarray, UUIDs, sbitmap, lockdep, zoned block, PM, and optional inline encryption.

Integration role: umbrella interface tying together BIOS, request queues, disks, sysfs/debugfs exposure, queue limits negotiation, holder/opening logic, zoned semantics, and driver callbacks. Most block drivers and many filesystems include this directly or transitively.

Risks: many helpers are config-sensitive and return plausible neutral values when features are disabled; callers must not confuse “unsupported” with “empty”. Queue limit updates require locking/freeze discipline. Zoned helpers depend on queue limits and optional zone plug infrastructure; misuse can break write ordering. Queue and disk structures have many lifetime and synchronization fields exposed only by convention here.

Study notes: treat `queue_limits` as the hardware contract, `request_queue` as the live execution object, and `gendisk` as device-model/public identity. The header is broad; following those three centers helps.

## `sources/bpf-next/include/linux/blkpg.h`
Purpose: compatibility wrapper around partition-table ioctl definitions.

Important symbols/configuration: includes UAPI `blkpg.h`, and under `CONFIG_COMPAT` defines `struct blkpg_compat_ioctl_arg` for 32-bit/64-bit ioctl argument translation.

Dependencies: `linux/compat.h`, `uapi/linux/blkpg.h`.

Integration role: small ABI adapter used by compat ioctl code paths that need stable layout conversion.

Risks: only covers the ioctl argument wrapper, not broader partition logic; compat handlers must still translate pointed-to payloads correctly elsewhere.

Study notes: this is pure ABI glue, not partition-management logic.

## `sources/bpf-next/include/linux/blktrace_api.h`
Purpose: block tracing control/data API, including optional runtime trace state and helper macros for adding trace messages.

Important symbols/configuration: under `CONFIG_BLK_DEV_IO_TRACE`, `struct blk_trace` stores relay channel, masks, bounds, PID/dev filter, dropped counter, and per-CPU buffers. Exported controls include `blk_trace_ioctl`, `blk_trace_setup/startstop/remove`, `blk_trace_shutdown`, and `blk_add_driver_data`. `blk_add_trace_msg` / `blk_add_cgroup_trace_msg` perform RCU-safe trace-note emission. Always available helpers include compat setup struct, `blk_fill_rwbs()`, and request trace accessors `blk_rq_trace_sector()` / `_nr_sectors()`.

Dependencies: `blk-mq.h`, `relay.h`, `compat.h`, UAPI trace definitions, list/block types; optional `sysfs.h` when tracing is enabled.

Integration role: tracing hook layer for the block stack, providing both control-plane setup and data-plane annotation helpers.

Risks: disabled-config macros silently return `-ENOTTY` or no-op, so user/kernel interfaces must handle absent tracing cleanly. Trace sector helpers intentionally zero out passthrough and unset-sector requests, which can affect tooling assumptions.

Study notes: the message macro pattern is a standard RCU-guarded optional subsystem access pattern.

## `sources/bpf-next/include/linux/blockgroup_lock.h`
Purpose: simple hashed per-blockgroup spinlock facility used by ext2/ext3-style block-group metadata paths.

Important symbols/configuration: `NR_BG_LOCKS` scales with CPU count under `CONFIG_SMP`, each lock is cacheline-aligned via `struct bgl_lock`, `struct blockgroup_lock` is just an array of them, `bgl_lock_init()` initializes all spinlocks, and `bgl_lock_ptr()` hashes `block_group` with `NR_BG_LOCKS - 1`.

Dependencies: `spinlock.h`, `cache.h`, and `ilog2`/`NR_CPUS` via transitive headers/config.

Integration role: low-overhead contention spreading: multiple block groups share a hashed lock set rather than one lock per group or one global lock.

Risks: this is hashing, not one-lock-per-group; unrelated groups can alias and contend. The mask-based lookup assumes `NR_BG_LOCKS` is a power of two, which the macro construction enforces.

Study notes: the implementation is intentionally minimal; the key design choice is cacheline alignment plus bounded lock array sizing.

## `sources/bpf-next/include/linux/bma150.h`
Purpose: platform header for the Bosch BMA150 accelerometer driver, exposing configuration constants and board-provided platform data.

Important symbols/configuration: driver name `BMA150_DRIVER`; range selectors `BMA150_RANGE_{2G,4G,8G}`; bandwidth selectors `BMA150_BW_*`; `struct bma150_cfg` for interrupt enables, thresholds, durations, hysteresis, range, and bandwidth; `struct bma150_platform_data` combining config with optional `irq_gpio_cfg()` callback.

Dependencies: none explicit beyond basic C/kernel types available through include context.

Integration role: board files or platform glue pass static sensor configuration into the driver without encoding register values directly in call sites.

Risks: field types are raw `unsigned char`/`bool`, so there is little type safety; callers must use the defined enums/macros correctly. This is legacy platform-data style, so lifetime and callback setup are external concerns.

Study notes: the header is purely configuration-facing; hardware protocol/register access is not exposed here.
