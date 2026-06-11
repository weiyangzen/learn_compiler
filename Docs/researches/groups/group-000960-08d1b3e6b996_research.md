## `sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/core.h`
Auto-generated Xtensa variant configuration header for the `test_kc705_hifi` core. It is the compile-time hardware contract for HAL, low-level kernel code, exception/interrupt setup, cache/TLB logic, and ABI-sensitive assembly.

Important symbols:
- ISA/features: `XCHAL_HAVE_WINDOWED=1`, `XCHAL_HAVE_DEBUG=1`, `XCHAL_HAVE_LOOPS=1`, `XCHAL_HAVE_THREADPTR=1`, `XCHAL_HAVE_BOOLEANS=1`, `XCHAL_HAVE_CP=1`, `XCHAL_HAVE_MAC16=1`, `XCHAL_HAVE_HIFI3=1`.
- Core identity/versioning: `XCHAL_CORE_ID`, `XCHAL_BUILD_UNIQUE_ID`, `XCHAL_HW_CONFIGID{0,1}`, `XCHAL_HW_VERSION_*`.
- Cache/MMU: 16 KiB I/D cache, 4-way, line-lockable, `XCHAL_HAVE_TLBS=1`, `XCHAL_HAVE_PTP_MMU=1`, spanning way enabled.
- Interrupt/vector layout: 22 interrupts, 3 timers, NMI present, explicit `XCHAL_INTn_LEVEL/TYPE`, external interrupt mappings, XEA2 vector addresses and offsets.

Dependencies/integration:
- Consumed indirectly via `<xtensa/config/core.h>` and other Xtensa HAL/kernel code.
- Depends on symbolic interrupt-type constants such as `XTHAL_INTTYPE_*` and timer sentinel macros from broader Xtensa headers.

Risks/study notes:
- This file is ABI- and boot-critical; mismatches against actual hardware break exception vectors, interrupt routing, save/restore logic, or MMU assumptions.
- Distinguish user-visible feature flags from privileged-only definitions guarded by `XTENSA_HAL_NON_PRIVILEGED_ONLY`.
- Notable variant traits versus simpler cores: HiFi3 present, MAC16 present, richer interrupt topology, relocatable vectors, TRAX/debug/MMU enabled.

## `sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/tie-asm.h`
Assembler-side save/restore macro definitions for this variant’s optional state and TIE/copressor state. It encodes the exact context-switch ABI for non-core Xtensa registers.

Important symbols:
- Selection bitmasks: `XTHAL_SAS_*` classify optional vs TIE state, compiler-used vs not, and caller/callee/global ABI handling.
- Non-coprocessor macros: `xchal_ncp_store` / `xchal_ncp_load` save `THREADPTR`, `ACCLO`, `ACCHI`, `M0..M3`, `BR`, `SCOMPARE1` depending on `select`/`alloc`.
- Coprocessor-1 macros: `xchal_cp1_store` / `xchal_cp1_load` for `AudioEngineLX`, saving user regs `AE_*`, register file `aed0..aed15`, and `u0..u3`.
- Scratch requirements: `XCHAL_NCP_NUM_ATMPS=1`, `XCHAL_CP1_NUM_ATMPS=1`, `XCHAL_SA_NUM_ATMPS=1`.

Dependencies/integration:
- Relies on assembler helpers like `xchal_sa_start` / `xchal_sa_align` defined elsewhere in Xtensa HAL assembly support.
- Uses Xtensa/TIE assembler mnemonics such as `rur.THREADPTR`, `AE_S64.I`, `AE_SALIGN64.I`; kernel context-switch / exception code must match these layouts.

Risks/study notes:
- Save-area offsets are manually advanced with `.Lxchal_ofs_` / `.Lxchal_pofs_`; any inconsistency with `tie.h` save-area metadata is fatal.
- `continue`, `ofs`, `select`, `alloc` make these macros reusable in larger save sequences; understanding partial-save behavior matters for exception paths.
- Empty macros for unconfigured coprocessors avoid conditional assembly elsewhere.

## `sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/tie.h`
C-side metadata companion to `tie-asm.h`. It describes coprocessor presence and the exact shape of save areas for optional/TIE state, enabling generic code/debug tooling to reason about context layout.

Important symbols:
- Coprocessor inventory: `XCHAL_CP_NUM=2`, `XCHAL_CP_MASK=0x82`, with CP1=`AudioEngineLX` and CP7=`XTIOP`.
- Save-area sizing: `XCHAL_CP1_SA_SIZE=184`, `XCHAL_NCP_SA_SIZE=36`, `XCHAL_TOTAL_SA_SIZE=240`, alignment 8.
- Register inventory macros: `XCHAL_NCP_SA_LIST(s)` and `XCHAL_CP1_SA_LIST(s)` enumerate every saved register with ABI kind, type, alignment, encoded debug number, register number, and bit width.
- Instruction-format tables: `XCHAL_OP0_FORMAT_LENGTHS` and `XCHAL_BYTE0_FORMAT_LENGTHS` describe instruction length decoding.

Dependencies/integration:
- Intended for HAL/kernel code that defines `XCHAL_SA_REG(...)` and expands the lists into tables or save logic.
- Must stay aligned with `tie-asm.h` actual store/load ordering and sizes.

Risks/study notes:
- CP7 exists logically but has zero save area here; that means code must not assume all configured CP IDs need context storage.
- `XCHAL_CP1_SA_NUM=26` matches a large HiFi3-style state footprint; this is materially different from the smaller HiFi2 variant below.
- The register descriptors are useful for debugging tools and for auditing ABI drift across variants.

## `sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/core.h`
Older Xtensa core configuration header for `test_mmuhifi_c3`. It serves the same role as the kc705 header but describes a different microarchitecture and peripheral mix.

Important symbols:
- ISA/features: `XCHAL_HAVE_WINDOWED=1`, `XCHAL_HAVE_THREADPTR=1`, `XCHAL_HAVE_BOOLEANS=1`, `XCHAL_HAVE_CP=1`, `XCHAL_HAVE_HIFI2=1`, but `XCHAL_HAVE_MAC16=0`, `XCHAL_HAVE_DIV32=0`, `XCHAL_HAVE_MUL32_HIGH=0`.
- SMP/coherency-related traits: `XCHAL_HAVE_MP_INTERRUPTS=1`, `XCHAL_HAVE_MP_RUNSTALL=1`, `XCHAL_DCACHE_IS_COHERENT=1`.
- Interrupts: only 12 total, 2 timers, no NMI, all normal interrupts at level 1, debug at level 2.
- MMU/vectors: XEA2, relocatable vectors, full PTP MMU, vector base reset virtual address `0xD0000000`.

Dependencies/integration:
- Consumed by Xtensa kernel/HAL code for this exact variant.
- Uses the same external Xtensa symbolic constants for interrupt typing and timer sentinels.

Risks/study notes:
- This is not interchangeable with the kc705 variant: different audio engine generation, interrupt layout, cache associativity, and vector addresses.
- The coherent D-cache and MP support materially affect low-level synchronization and cache-management assumptions.
- `XCHAL_HAVE_ABSOLUTE_LITERALS=1` is another architectural difference relevant to code generation.

## `sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie-asm.h`
Assembler save/restore definitions for the `test_mmuhifi_c3` TIE state. Similar purpose to the kc705 version, but the preserved state is much smaller and matches HiFi2-era register files.

Important symbols:
- Selection flags: same `XTHAL_SAS_*` bitmask scheme.
- NCP save/restore: `xchal_ncp_store/load` only cover `BR`, `SCOMPARE1`, and `THREADPTR`.
- CP1 save/restore: `xchal_cp1_store/load` handle `AudioEngineLX` state using `AE_SP24X2S.I` / `AE_SQ56S.I` on store and `AE_LP24X2.I` / `AE_LQ56.I` on load, plus user regs `AE_OVF_SAR`, `AE_BITHEAD`, `AE_TS_FTS_BU_BP`, `AE_SD_NO`.
- Scratch count remains minimal: `XCHAL_NCP_NUM_ATMPS=1`, `XCHAL_CP1_NUM_ATMPS=1`.

Dependencies/integration:
- Depends on external assembler save-area helpers and TIE instruction support.
- Kernel context-switch / exception assembly for this variant must use these macros or exact equivalent layout.

Risks/study notes:
- Store/load pointer arithmetic differs from the kc705 version; here the layout is 112 bytes and the load path jumps forward before reloading packed regfiles.
- The register names and instruction forms (`aep*`, `aeq*`) show this is a different audio engine ABI than the kc705 HiFi3 variant.
- No `alloc` parameter support here; interface is simpler than the newer header.

## `sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie.h`
C metadata for the `test_mmuhifi_c3` TIE configuration. It documents the smaller `AudioEngineLX` save area and the optional non-coprocessor state.

Important symbols:
- Coprocessor inventory: `XCHAL_CP_NUM=1`, only CP1 present, `XCHAL_CP_MASK=0x02`.
- Save-area sizing: `XCHAL_CP1_SA_SIZE=112`, `XCHAL_NCP_SA_SIZE=12`, `XCHAL_TOTAL_SA_SIZE=128`.
- Save lists: `XCHAL_NCP_SA_LIST(s)` covers `br`, `scompare1`, `threadptr`; `XCHAL_CP1_SA_LIST(s)` covers `ae_*` user regs and register files `aep0..aep7`, `aeq0..aeq3`.
- `XCHAL_OP0_FORMAT_LENGTHS` gives per-op0 instruction lengths.

Dependencies/integration:
- Used by generic save-area expansion, debug, and ABI-aware tooling.
- Must match the assembly macros in `tie-asm.h`.

Risks/study notes:
- The CP1 state is significantly smaller than the kc705 variant; cross-variant code must key off these macros, not hard-coded sizes.
- `ae_ovf_sar` is recorded as 7 bits here and `ae_sd_no` as 28 bits, reflecting packed architectural definitions rather than plain 32-bit semantics.
- No byte0 full table here, unlike the kc705 header.

## `sources/bpf-next/block/Kconfig`
Top-level Kconfig for the Linux block layer. It gates whether the block subsystem exists at all and exposes feature toggles for integrity, throttling, cgroup controls, zoned devices, debugfs, encryption, schedulers, and related support libraries.

Important symbols/configuration:
- `menuconfig BLOCK` defaults on, selects `FS_IOMAP` and `SBITMAP`.
- Feature toggles include `BLK_DEV_INTEGRITY`, `BLK_DEV_ZONED`, `BLK_DEV_THROTTLING`, `BLK_WBT`, `BLK_SED_OPAL`, `BLK_INLINE_ENCRYPTION`, `BLOCK_LEGACY_AUTOLOAD`, `BLOCK_HOLDER_DEPRECATED`.
- Several hidden/internal bools (`BLK_RQ_ALLOC_TIME`, `BLK_CGROUP_RWSTAT`, `BLK_MQ_STACKING`, `BLK_ICQ`) support internal dependency wiring.
- Includes subordinate configs via `source "block/partitions/Kconfig"` and `source "block/Kconfig.iosched"`.

Dependencies/integration:
- The symbols here directly control object inclusion in `block/Makefile`.
- Multiple entries depend on `BLK_CGROUP`, `DEBUG_FS`, `KEYS`, `NVME_FC`, or select crypto/checksum helpers.

Risks/study notes:
- `BLOCK_LEGACY_AUTOLOAD` and `BLK_DEV_WRITE_MOUNTED` preserve legacy/unsafe behaviors; both matter for compatibility vs hardening.
- Some options are infrastructure-only and not intended for manual selection.
- Useful map when reading `bdev.c`, `bfq-cgroup.c`, and optional block-layer modules.

## `sources/bpf-next/block/Makefile`
Build manifest for the block subsystem. It defines the always-built core objects and conditionally adds feature-specific objects based on Kconfig symbols.

Important symbols/configuration:
- Core `obj-y` includes `bdev.o`, `bio.o`, `blk-core.o`, `blk-mq*.o`, `genhd.o`, `badblocks.o`, `partitions/`, `disk-events.o`, and more.
- Conditional objects match Kconfig: `blk-cgroup*.o`, `blk-throttle.o`, `blk-iolatency.o`, `blk-iocost.o`, `mq-deadline.o`, `kyber-iosched.o`, `bfq.o`, `bio-integrity*.o`, `blk-zoned.o`, `blk-wbt.o`, `blk-crypto*.o`, `holder.o`.
- BFQ is grouped via `bfq-y := bfq-iosched.o bfq-wf2q.o bfq-cgroup.o`.

Dependencies/integration:
- This file is the direct bridge from Kconfig symbols to compiled translation units.
- The presence of `badblocks.o`, `bdev.o`, and `bfq-cgroup.o` confirms they are core block-layer components rather than tests or tools.

Risks/study notes:
- Reading Makefile alongside Kconfig quickly shows which features are optional vs unconditional.
- Grouped targets like `bfq.o` hide multi-file composition; scheduler logic is spread across several sources.

## `sources/bpf-next/block/badblocks.c`
Core implementation of the block layer’s bad-block table: range insertion, clearing, querying, sysfs serialization, and lifecycle management. The file is algorithm-heavy and explicitly documents its range-merging/overwriting model.

Important symbols:
- Search helpers: `prev_by_hint()`, `prev_badblocks()` find the relevant existing extent, with a fast-path hint to reduce repeated binary searches.
- Merge/overwrite helpers: `can_merge_front()`, `front_merge()`, `can_combine_front()`, `front_combine()`, `can_front_overwrite()`, `front_overwrite()`, `try_adjacent_combine()`.
- Clear helpers: `front_clear()`, `front_splitting_clear()`.
- Public API: `badblocks_check()`, `badblocks_set()`, `badblocks_clear()`, `ack_all_badblocks()`, `badblocks_show()`, `badblocks_store()`, `badblocks_init()`, `devm_init_badblocks()`, `badblocks_exit()`.

Dependencies/integration:
- Relies on `struct badblocks`, `struct badblocks_context`, and macros like `BB_OFFSET`, `BB_END`, `BB_LEN`, `BB_ACK`, `BB_MAKE`, `MAX_BADBLOCKS`, `set_changed()` from `<linux/badblocks.h>`.
- Uses seqlock for concurrent readers/writers: writes under `write_seqlock_irq*`, readers retry with `read_seqbegin/read_seqretry`.
- Sysfs helpers expose ranges as `"start length\n"` pairs and route writes back through `badblocks_set()`.

Risks:
- Complex in-place `memmove()` updates make off-by-one/count bugs the primary correctness hazard.
- `_badblocks_set()` may partially mutate state before returning failure if later insertion runs out of space; the comment explicitly says partial setting is treated as failure.
- `badblocks_show()` sets `bb->unacked_exist = 0` when showing unacked entries and finding none, but does so outside a write lock; that is a small state-maintenance subtlety worth reviewing.
- Shift-based rounding changes user-requested ranges before set/check/clear.

Study notes:
- The long header comment is effectively the algorithm spec; the code follows those numbered cases closely.
- The ack/unacked bit is semantically important: it changes overwrite permissions and `badblocks_check()` return value (`-1` for any unacknowledged overlap).
- `ack_all_badblocks()` both flips ack bits and opportunistically merges adjacent ranges afterwards.

## `sources/bpf-next/block/bdev.c`
Implementation of block-device object lifecycle, open/close/claim semantics, cache invalidation, blocksize negotiation, freeze/thaw hooks, and the pseudo-filesystem that backs block device inodes.

Important symbols:
- Object/container helpers: `struct bdev_inode`, `BDEV_I()`, `BD_INODE()`, `I_BDEV()`, `file_bdev()`.
- Cache/page management: `kill_bdev()`, `invalidate_bdev()`, `truncate_bdev_range()`, `sync_blockdev*()`.
- Blocksize handling: `set_init_blocksize()`, `bdev_validate_blocksize()`, `set_blocksize()`, `sb_set_blocksize()`, `sb_min_blocksize()`.
- Freeze/thaw: `bdev_freeze()`, `bdev_thaw()`.
- Pseudo-fs lifecycle: `bdev_alloc_inode()`, `bdev_free_inode()`, `bdev_cache_init()`, `bdev_alloc()`, `bdev_add()`, `bdev_drop()`.
- Open/claim path: `bd_prepare_to_claim()`, `bd_abort_claiming()`, `bdev_open()`, `bdev_release()`, `bdev_fput()`, `blkdev_get_no_open()`, `bdev_file_open_by_dev()`, `bdev_file_open_by_path()`.
- Misc exported helpers: `lookup_bdev()`, `bdev_mark_dead()`, `sync_bdevs()`, `bdev_statx()`, `disk_live()`, `block_size()`.

Dependencies/integration:
- Central integration point between VFS (`inode`, `file`, pseudo fs), gendisk/driver `fops`, device cgroups, security hooks, page cache, and event polling.
- `block/Kconfig` affects behavior through `CONFIG_BLK_DEV_WRITE_MOUNTED` and legacy autoload support.
- Uses disk holder operations (`freeze`, `thaw`, `mark_dead`) when provided; otherwise falls back to generic sync behavior.

Risks:
- Claiming/open flow is concurrency-sensitive: `bdev_lock`, per-disk `open_mutex`, `bd_holder_lock`, and wait-on-`bd_claiming` must stay ordered correctly.
- Write restriction logic (`bd_writers`, `BLK_OPEN_RESTRICT_WRITES`, boot param `bdev_allow_write_mounted`) is easy to misuse and has direct filesystem-safety implications.
- `set_blocksize()` has a subtle folio-size invalidation sequence; comments explain a real crash hazard if ordering is wrong.

Study notes:
- The pseudo-fs exists so block devices have inodes/mappings independent of device-node dentries.
- Exclusive opens are holder-based and nest for the same holder.
- `bdev_release()` may sync before taking `open_mutex` as an optimization for likely-last-closer behavior.

## `sources/bpf-next/block/bfq-cgroup.c`
BFQ scheduler’s blk-cgroup integration layer. It wires BFQ groups to blkcg policy data, maintains per-cgroup statistics, exposes cgroup files, and handles queue migration when a process changes cgroup or a group goes offline.

Important symbols:
- Debug stats helpers under `CONFIG_BFQ_CGROUP_DEBUG`: `bfq_stat_*`, flag helpers for waiting/idling/empty state, time/queue-depth accounting.
- Group/policy conversion helpers: `pd_to_bfqg()`, `bfqg_to_blkg()`, `blkg_to_bfqg()`, `bfqg_parent()`, `bfqq_group()`.
- Refcounting/lifetime: `bfqg_get()`, `bfqg_put()`, `bfqg_and_blkg_get()`, `bfqg_and_blkg_put()`.
- Policy object lifecycle: `bfq_cpd_alloc/free()`, `bfq_pd_alloc/init/free/reset_stats()`, `blkcg_policy_bfq`.
- Migration/reparenting: `bfq_bic_update_cgroup()`, `__bfq_bic_change_cgroup()`, `bfq_bfqq_move()`, `bfq_pd_offline()`, `bfq_reparent_active_queues()`.
- User-visible cgroup knobs: `bfq.weight`, `bfq.weight_device`, plus many stats files in legacy mode and debug builds.

Dependencies/integration:
- Deeply coupled with BFQ internals (`bfq-iosched.h`, scheduler lock, service trees, entities, queues) and the block cgroup framework (`blkcg`, `blkg_policy_data`, `blkg_rwstat_*`).
- Build behavior depends on `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG`; stubbed no-op implementations are provided when disabled.
- Statistics are exported through cgroup file tables `bfq_blkcg_legacy_files[]` and `bfq_blkg_files[]`.

Risks:
- Queue migration is tricky because queues may be merged/cooperative, in service, idle, or pending; `bfq_sync_bfqq_move()` handles broken merge chains conservatively by detaching.
- Lifetime management spans BFQ group refs and blkcg_gq refs simultaneously; mistakes would create UAFs during cgroup offlining.
- Some recursive stat collection assumes queue lock protection and online descendants.

Study notes:
- `bfq_link_bfqg()` lazily hooks blkcg groups into BFQ’s private hierarchy.
- Offline handling does not preserve post-offline completions; the comment explicitly accepts lost stats after `bfqg_stats_xfer_dead()`.
- Comparing the enabled and stubbed halves is useful to see the minimal contract BFQ core expects from cgroup support.
