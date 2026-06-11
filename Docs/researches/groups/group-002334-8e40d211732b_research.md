## `sources/bpf-next/drivers/mtd/mtdpstore.c`
- Purpose: pstore/blk backend over an MTD partition, exposing persistent dmesg records with normal read/write/erase paths and a reduced panic-write path.
- Important symbols/config: global `oops_cxt` tracks `pstore_blk_config`, `pstore_device_info`, target `mtd`, and three bitmaps: `usedmap`, `rmmap`, `badmap`. Core callbacks are `mtdpstore_read()`, `mtdpstore_write()`, `mtdpstore_erase()`, and `mtdpstore_panic_write()`. `mtdpstore_notify_add()` validates partition size, erase size, and `kmsg_size` alignment before `register_pstore_device()`.
- Dependencies/integration: uses MTD APIs (`mtd_read`, `mtd_write`, `mtd_erase`, `mtd_block_isbad`, `mtd_panic_write`) plus pstore/blk config/device registration. Device discovery is via `register_mtd_user()` notifier and either MTD index or name matching from `pstore_blk_get_config()`.
- Risks: `mtdpstore_flush_removed_do()` reads a whole eraseblock into `buf` but writes back each zone from the same unadvanced `buf` pointer, so later zones would be restored with the first zone’s contents. `mtdpstore_is_empty()` only checks up to `min(size, writesize / 4)` bytes, so non-`0xFF` data later in the record can be misclassified as empty. `badmap` is relied on for panic writes because no bad-block query is attempted there.
- Study notes: lazy erase behavior is central: unlink marks zones unused, erases immediately only when the whole eraseblock becomes free, otherwise defers cleanup until device removal. `mtdpstore_security()` proactively ensures at least one writable zone exists for future panic logging.

## `sources/bpf-next/drivers/mtd/mtdsuper.c`
- Purpose: shared helper for mounting MTD-backed filesystems by turning an `mtd_info` into a VFS superblock.
- Important symbols/config: `get_tree_mtd()` parses mount sources in `mtd:<name>`, `mtd<number>`, or legacy `/dev/mtdblockN` form. `mtd_get_sb()` allocates/reuses the superblock with `sget_dev()`, sets `sb->s_mtd`/`sb->s_bdi`, and delegates filesystem-specific setup to `fill_super`. `kill_mtd_super()` pairs shutdown with `put_mtd_device()`.
- Dependencies/integration: depends on the VFS `fs_context` mount API, `mtdcore` device lookup helpers, and optionally block-device lookup under `CONFIG_BLOCK`. Exported helpers are intended for MTD-backed filesystem drivers.
- Risks: legacy block-device mounting remains supported only when `CONFIG_BLOCK` is enabled; otherwise callers must use the MTD-specific source syntax. Error reporting is mount-context based (`errorf`, `invalf`) and only covers visible parsing branches.
- Study notes: the file is intentionally thin glue; filesystem policy lives in per-filesystem `fill_super()` implementations, while MTD lifetime handling is centralized here.

## `sources/bpf-next/drivers/mtd/mtdswap.c`
- Purpose: exposes an MTD partition as a swap block device with wear leveling, bad-block handling, and garbage collection.
- Important symbols/config: `struct mtdswap_dev` owns page mapping tables (`page_data`, `revmap`), eraseblock metadata (`swap_eb`), RB-tree buckets for clean/used/fragmented/dirty/failing blocks, GC thresholds (`CLEAN_BLOCK_THRESHOLD`, `LOW_FRAG_GC_THRESHOLD`), and module params `partitions`, `spare_eblocks`, `header`. Key paths are `mtdswap_writesect()`, `mtdswap_readsect()`, `mtdswap_discard()`, `mtdswap_gc()`, and OOB marker scan/write helpers.
- Dependencies/integration: built on `mtd_blktrans`; uses page-sized logical sectors over eraseblock-managed NAND-like media, OOB markers for clean/dirty state, debugfs stats, and MTD bad-block / erase / read / write APIs.
- Risks: `mtdswap_wlfreq()` uses unsigned arithmetic with `x = dist - base` after capping `dist <= base`, which underflows and makes the wear-level frequency calculation suspicious. `mtdswap_store_eb()` can first place an eraseblock in `BITFLIP`/`FAILING` and then immediately reclassify it by fragmentation/usage, so health-state bucketing is easy to misread and may be unintentionally overridden. Recovery logic is complex enough that short reads/writes, marker corruption, or repeated retries can strand pages as `BLOCK_ERROR`.
- Study notes: mapping is log-structured: writes always allocate new pages, `revmap` links physical page to swap page, and GC relocates live pages out of victim eraseblocks before erase/reuse. Clean/dirty markers live in OOB, so OOB availability is a hard prerequisite.

## `sources/bpf-next/drivers/mtd/nand/Kconfig`
- Purpose: top-level NAND subsystem configuration menu, including raw NAND, SPI NAND, OneNAND, and ECC-engine selection.
- Important symbols/config: `MTD_NAND_CORE` is the base tristate; `MTD_NAND_ECC` gates generic ECC support; software engines are `MTD_NAND_ECC_SW_HAMMING`, `MTD_NAND_ECC_SW_HAMMING_SMC`, `MTD_NAND_ECC_SW_BCH`; hardware engines are `MTD_NAND_ECC_MXIC`, `MTD_NAND_ECC_MEDIATEK`, `MTD_NAND_ECC_REALTEK`.
- Dependencies/integration: pulls submenus from `onenand/`, `raw/`, and `spi/`. Hardware ECC options depend on MMIO/DMA/platform symbols and select `MTD_NAND_ECC`.
- Risks: configuration semantics matter: enabling a specific ECC engine only builds support; actual runtime selection still depends on device-tree/user configuration and engine matching in the core.
- Study notes: this file is the feature matrix for the code in `ecc.c`, `ecc-sw-*`, and SoC-specific ECC drivers.

## `sources/bpf-next/drivers/mtd/nand/Makefile`
- Purpose: build wiring for generic NAND core, ECC engines, and subdirectories.
- Important symbols/config: `nandcore-objs := core.o bbt.o`, with optional ECC pieces appended through `nandcore-$(CONFIG_MTD_NAND_ECC)` and specific engine symbols. Standalone objects include `ecc-mtk.o`, `ecc-realtek.o`, and shared `qpic_common.o` for Qualcomm-related configs.
- Dependencies/integration: object composition mirrors Kconfig. `obj-y += onenand/ raw/ spi/` always descends into those directories, leaving actual object inclusion to subdir Kconfig/Makefiles.
- Risks: none in logic, but the split between `nandcore` aggregation and separately built ECC drivers is important when tracing symbol provenance.
- Study notes: useful as the high-level map of which source files actually become part of `nandcore` versus standalone platform drivers.

## `sources/bpf-next/drivers/mtd/nand/bbt.c`
- Purpose: in-memory bad-block-table support for generic NAND devices.
- Important symbols/config: `nanddev_bbt_init()` allocates a compact bitmap sized by `fls(NAND_BBT_BLOCK_NUM_STATUS)` bits per eraseblock. `nanddev_bbt_get_block_status()` and `nanddev_bbt_set_block_status()` pack/unpack variable-width status values across `unsigned long` boundaries.
- Dependencies/integration: called from `nanddev_init()` / `nanddev_cleanup()` in `core.c`; queried by `nanddev_isbad()` and `nanddev_isreserved()`.
- Risks: `nanddev_bbt_update()` is a stub returning success, so there is no on-flash BBT persistence here. Any persistence must come from separate bad-block markers or other layers.
- Study notes: this file is mostly bit packing logic; understanding `entry -> bit offset -> possibly spanning two longs` is the key implementation detail.

## `sources/bpf-next/drivers/mtd/nand/core.c`
- Purpose: generic NAND device framework: erased-buffer checks, BBT-backed bad-block policy, generic erase helpers, ECC engine selection/init, and base `nand_device` initialization.
- Important symbols/config: `nand_check_erased_ecc_chunk()` is the erased-page heuristic that checks data, ECC, and optional OOB, then normalizes corrected erased content back to `0xFF`. `nanddev_isbad()` lazily populates the BBT via `ops->isbad()`. `nanddev_markbad()` updates low-level markers and the in-memory BBT. `nanddev_ecc_engine_init()` chooses none/software/on-die/on-host ECC via user/default config and `nand_ecc_init_ctx()`. `nanddev_init()` seeds `mtd_info` geometry from `nand_memory_organization`.
- Dependencies/integration: bridges `struct nand_device` ops with generic MTD fields and with the ECC-engine abstraction in `ecc.c`. Uses BBT helpers from `bbt.c`.
- Risks: BBT persistence is not implemented in this layer, so worn/reserved state is only cached in memory unless the chip/controller’s own bad-block marking is authoritative. `nanddev_isbad()` bypasses checks entirely when `mtd_check_expert_analysis_mode()` is active.
- Study notes: this is the central policy file for generic NAND. Most controller drivers supply low-level ops and requirements; this layer turns them into common MTD behavior.

## `sources/bpf-next/drivers/mtd/nand/ecc-mtk.c`
- Purpose: MediaTek NAND ECC controller driver and public helper API used by NAND host drivers.
- Important symbols/config: `struct mtk_ecc_caps` captures SoC differences: supported strengths, register layout, error bitfield format, parity bits, and per-page IRQ behavior. Exported APIs include `of_mtk_ecc_get()`, `mtk_ecc_enable()`, `mtk_ecc_disable()`, `mtk_ecc_wait_done()`, `mtk_ecc_encode()`, `mtk_ecc_get_stats()`, `mtk_ecc_adjust_strength()`, and `mtk_ecc_get_parity_bits()`. DT compatibles cover `mt2701`, `mt2712`, `mt7622`, `mt7986`.
- Dependencies/integration: platform driver with MMIO, IRQ, DMA mapping, and clock management. Intended to be referenced via the `nand-ecc-engine` phandle by MediaTek NAND controllers.
- Risks: `mtk_ecc_get()` calls `clk_prepare_enable()` without checking its return value before reinitializing hardware. Locking is lifecycle-sensitive: `mtk_ecc_enable()` takes `ecc->lock`, and callers must reliably pair it with `mtk_ecc_disable()`.
- Study notes: encode/decode setup is register-driven, not request-driven at the MTD layer. The driver exposes a reusable engine primitive rather than a full NAND controller.

## `sources/bpf-next/drivers/mtd/nand/ecc-mxic.c`
- Purpose: Macronix DPE hardware ECC engine, supporting both external and pipelined integration models.
- Important symbols/config: `struct mxic_ecc_engine` wraps registers, IRQ/completion, and two `nand_ecc_engine` objects (`external_engine`, `pipelined_engine`). `struct mxic_ecc_ctx` tracks per-page geometry, parity/meta sizes, request-tweaking buffers, and status-byte handling. Key hooks are `mxic_ecc_init_ctx_*()`, `mxic_ecc_prepare_io_req_*()`, `mxic_ecc_finish_io_req_*()`, and `mxic_ecc_process_data_pipelined()`. Custom OOB layout ops place metadata before parity.
- Dependencies/integration: registered as an on-host ECC engine, matched via DT `nand-ecc-engine`. Uses DMA SG lists plus request tweaking from `ecc.c`. Pipelined mode is consumed by host controllers that call the exported pipelined helpers.
- Risks: the implementation is tightly coupled to hardware-reported spare layout; init rejects any mismatch between driver-derived per-step OOB geometry and DPE register values. External-mode writes and reads iterate step-by-step under a mutex, so pairing prepare/finish correctly is mandatory.
- Study notes: this driver’s distinctive feature is the inserted per-step status bytes (`STAT_BYTES`) that must be removed/reinserted around normal OOB buffers.

## `sources/bpf-next/drivers/mtd/nand/ecc-realtek.c`
- Purpose: Realtek RTL93xx hardware ECC engine exposed as an external on-host NAND ECC engine.
- Important symbols/config: the driver hardcodes two BCH modes (`RTL_ECC_BCH6`, `RTL_ECC_BCH12`) but `rtl_ecc_check_support()` currently only accepts user config `algo=bch`, `strength=6`, `placement=oob`, `step_size=512`, page size `2048`, and OOB size `>=64`. Custom OOB layout reserves BBM bytes inside the first 6-byte free chunk. The engine exchanges a fixed DMA buffer containing 512-byte data plus free/parity bytes.
- Dependencies/integration: platform MMIO via regmap and a preallocated noncoherent DMA buffer. Registered through `nand_ecc_register_on_host_hw_engine()`.
- Risks: support is intentionally narrow; many geometries and even BCH12 are compiled in conceptually but rejected by the runtime capability check. The engine uses active polling rather than interrupts, which is simpler but can affect latency/CPU cost.
- Study notes: decode fallback to `nand_check_erased_ecc_chunk()` is important because erased blocks can look like ECC failures even though they are valid empty data.

## `sources/bpf-next/drivers/mtd/nand/ecc-sw-bch.c`
- Purpose: software BCH ECC engine built on the generic BCH library.
- Important symbols/config: `nand_ecc_sw_bch_calculate()` computes parity and XORs an `eccmask` so erased pages form valid codewords. `nand_ecc_sw_bch_correct()` runs `bch_decode()` and flips data bits in-place. `nand_ecc_sw_bch_init_ctx()` derives or maximizes `step_size`, `strength`, and `code_size`, allocates scratch buffers, and validates the OOB layout’s ECC-byte capacity.
- Dependencies/integration: selected through the generic ECC engine layer in `ecc.c`; depends on `lib/bch.c`, request tweaking helpers, and MTD OOB layout operations.
- Risks: only large-page chips (`oobsize >= 64`) are accepted. Strength maximization depends entirely on available OOB bytes after reserving 2 BBM bytes, so board-supplied layouts matter. Uncorrectable chunks are logged with `pr_err`, which can be noisy on degraded media.
- Study notes: the init path is where most policy lives; the read/write hooks are straightforward chunked calculate/extract/correct loops.

## `sources/bpf-next/drivers/mtd/nand/ecc-sw-hamming.c`
- Purpose: software 1-bit Hamming ECC engine for 256- or 512-byte steps.
- Important symbols/config: core logic lives in `ecc_sw_hamming_calculate()` and `ecc_sw_hamming_correct()`, using large precomputed parity/address lookup tables and optional SmartMedia byte ordering (`sm_order`). `nand_ecc_sw_hamming_init_ctx()` selects default OOB layouts for 8/16/64/128-byte OOB devices and sets `strength = 1`.
- Dependencies/integration: another generic ECC engine implementation consumed through `ecc.c`; uses request tweaking and MTD OOB layouts.
- Risks: if no custom OOB layout exists, only a small set of OOB sizes is supported. The low-level calculator assumes aligned buffers for best performance; unaligned access is not forbidden but is explicitly noted as a penalty.
- Study notes: unlike BCH, this engine is fixed-function and compact. The correction path distinguishes data-bit errors, ECC-bit errors, and uncorrectable syndromes entirely from the three ECC bytes.

## `sources/bpf-next/drivers/mtd/nand/ecc.c`
- Purpose: generic NAND ECC engine framework, default OOB layout helpers, device-tree ECC config parsing, request-bounce/tweaking, and on-host engine registry.
- Important symbols/config: the abstraction surface is `nand_ecc_init_ctx()`, `nand_ecc_prepare_io_req()`, `nand_ecc_finish_io_req()`, and cleanup. OOB layout helpers cover small-page, large-page, and legacy large-page Hamming layouts. DT parsing populates `nand->ecc.user_conf` from `nand-no-ecc-engine`, `nand-use-soft-ecc-engine`, `nand-ecc-engine`, `nand-ecc-placement`, `nand-ecc-algo`, `nand-ecc-step-size`, `nand-ecc-strength`, and `nand-ecc-maximize`. Engine discovery uses a global `on_host_hw_engines` list.
- Dependencies/integration: this is the hub tying together NAND controllers, software engines, and platform ECC drivers. Request-tweaking helpers ensure full-page/full-OOB coverage so ECC logic can safely run on partial user requests.
- Risks: `nand_ecc_tweak_req()` rewrites requests to use bounce buffers; every caller must later run `nand_ecc_restore_req()` or data/OOB results will not be copied back correctly. On-host engine matching is strict: DT phandle lookup must resolve to the exact registered engine device.
- Study notes: this file is mostly policy and plumbing rather than math. It is the right place to understand how engine type, placement, and algorithm selection flow from DT/user config into concrete engine objects.

## `sources/bpf-next/drivers/mtd/nand/onenand/Kconfig`
- Purpose: configuration menu for OneNAND core support and board/controller-specific glue.
- Important symbols/config: `MTD_ONENAND` gates the subsystem. Optional features include `MTD_ONENAND_VERIFY_WRITE`, `MTD_ONENAND_OTP`, and `MTD_ONENAND_2X_PROGRAM`. Platform variants are `MTD_ONENAND_GENERIC`, `MTD_ONENAND_OMAP2`, and `MTD_ONENAND_SAMSUNG`.
- Dependencies/integration: options depend on MMIO and, for SoC-specific drivers, the relevant architecture/platform symbols such as `OMAP_GPMC` or Samsung SoCs.
- Risks: `2X_PROGRAM` changes the effective page/block interpretation for supported chips, so consumers need to understand that logical geometry can diverge from simpler OneNAND expectations.
- Study notes: this file is the feature gate for the `onenand/` subtree, especially the generic platform glue in `generic.c`.

## `sources/bpf-next/drivers/mtd/nand/onenand/Makefile`
- Purpose: build wiring for OneNAND core and platform-specific support.
- Important symbols/config: `onenand-objs = onenand_base.o onenand_bbt.o` form the main core, enabled by `CONFIG_MTD_ONENAND`. Separate platform modules are `generic.o`, `onenand_omap2.o`, and `onenand_samsung.o`.
- Dependencies/integration: maps directly to the Kconfig symbols in `onenand/Kconfig`.
- Risks: none in code logic; it mainly tells you that generic platform glue is distinct from the shared OneNAND core object.
- Study notes: use this file to separate “core OneNAND implementation” from “platform attachment layer”.

## `sources/bpf-next/drivers/mtd/nand/onenand/generic.c`
- Purpose: generic platform-driver glue that maps a memory resource into a `onenand_chip`, scans the device, and registers MTD partitions.
- Important symbols/config: `struct onenand_info` bundles `mtd_info` and `onenand_chip`. `generic_onenand_probe()` allocates the wrapper, reserves/remaps the MMIO range, pulls `mmcontrol` and partition info from `struct onenand_platform_data`, obtains an IRQ, runs `onenand_scan()`, and calls `mtd_device_register()`. `generic_onenand_remove()` releases the scan and MMIO resources.
- Dependencies/integration: depends on platform resources, `onenand_scan()/onenand_release()`, and optional platform partition data. Driver name is `"onenand-flash"`.
- Risks: `generic_onenand_probe()` stores `err = mtd_device_register(...)` but then unconditionally sets drvdata and returns `0`, so registration failure is silently ignored and cleanup is skipped. Probe also requires `platform_get_irq()` success even though the visible code does not otherwise use the IRQ directly.
- Study notes: this is minimal attachment code; the real flash protocol behavior lives in the shared OneNAND core, not here.
