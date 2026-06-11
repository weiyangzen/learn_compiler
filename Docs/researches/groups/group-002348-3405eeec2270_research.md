## `sources/bpf-next/drivers/mtd/spi-nor/spansion.c`
- Purpose: vendor backend for Spansion/Cypress SPI-NOR parts. It defines part tables plus vendor-specific fixups for status clearing, address mode selection, page size, ECC behavior, quad enable, and octal DTR transitions.
- Important symbols: `USE_CLSR`/`USE_CLPEF` select the sticky-error clear opcode stored in `struct spansion_nor_params`; `cypress_nor_sr_ready_and_clear*()` turns vendor status bits into generic ready/error handling; `cypress_nor_set_addr_mode_nbytes()` infers current 3-byte vs 4-byte mode by cross-checking `RDSR` vs `RDAR`; `s25fs256t_fixups`, `s25hx_t_fixups`, `s28hx_t_fixups`, `s25fs_s_nor_fixups` patch broken or incomplete SFDP/BFPT descriptions.
- Dependencies: relies heavily on generic SPI-NOR core hooks from `core.h` and `linux/mtd/spi-nor.h` such as `spi_nor_read_any_reg()`, `spi_nor_write_any_volatile_reg()`, `spi_nor_read_id()`, SFDP fixup callbacks, protocol enums, and `SPI_MEM_OP` helpers.
- Integration role: this file plugs into the manufacturer dispatch via `spi_nor_spansion`, and its `late_init`/`post_bfpt`/`post_sfdp` hooks override default core behavior for parts whose SFDP tables, addressing mode, erase opcodes, or xSPI metadata are insufficient.
- Risks: much of the logic assumes vendor register maps are accurate and readable under the current protocol; failures during mode switching or address-mode detection can strand the device in an unexpected protocol/address state. Several fixups intentionally override SFDP-advertised values, so regressions can appear if future parts reuse IDs with different behavior.
- Study notes: the key pattern is “generic core plus targeted post-SFDP repair.” Read the file in three layers: common helpers, family-specific fixups, then `spansion_nor_parts[]` entries that opt specific chips into those behaviors.

## `sources/bpf-next/drivers/mtd/spi-nor/sst.c`
- Purpose: SST manufacturer support, mainly special write sequencing for older SST byte/AAI programming parts and custom locking behavior for SST26VF devices.
- Important symbols: `SST_WRITE` marks parts that need `sst_nor_write()` instead of the generic MTD write path; `sst_nor_write_data()` switches between `SPINOR_OP_BP` and `SPINOR_OP_AAI_WP`; `sst26vf_nor_locking_ops` only supports full-chip unlock via `spi_nor_global_block_unlock()`.
- Dependencies: uses generic SPI-NOR helpers from `core.h` for prep/lock, write enable/disable, controller I/O, and lock registration.
- Integration role: `sst_nor_fixups.late_init` swaps in the custom write function based on `mfr_flags`; `sst26vf_nor_fixups` installs vendor locking ops for the SST26VF family.
- Risks: `sst_nor_write()` is stateful (`nor->sst_write_second`) and depends on exact command ordering and WEL behavior; partial or interrupted writes are sensitive. SST26VF lock support is intentionally limited, so callers expecting range lock/unlock get `-EOPNOTSUPP` or `-EINVAL`.
- Study notes: the parts table is mostly declarative; the real behavior difference is that some SST chips cannot use the normal page-program path and must alternate one-byte and AAI two-byte transactions.

## `sources/bpf-next/drivers/mtd/spi-nor/swp.c`
- Purpose: generic software write-protection implementation for SPI-NOR parts whose lock state is encoded in status-register BP/TB bits.
- Important symbols: `spi_nor_get_sr_bp_mask()` and `spi_nor_get_sr_tb_mask()` normalize vendor flag variants; `spi_nor_get_locked_range_sr()` converts SR bitfields into a locked byte range; `spi_nor_sr_lock()` and `spi_nor_sr_unlock()` compute the smallest compatible top/bottom protected region and write it back with `spi_nor_write_sr_and_check()`.
- Dependencies: depends on core flag definitions (`SNOR_F_HAS_SR_*`, `SNOR_F_HAS_LOCK`, `SNOR_F_NO_WP`) and core helpers for SR read/write plus MTD lock wrappers.
- Integration role: `spi_nor_init_default_locking_ops()` installs these SR-based locking ops as the default backend, and `spi_nor_set_mtd_locking_ops()` exposes them through `mtd->_lock/_unlock/_is_locked`.
- Risks: this backend only models classic BP/TB semantics and explicitly does not handle newer `SEC`/`CMP` schemes. It also only supports lock regions representable as powers of two from top or bottom; irregular range requests return `-EINVAL`.
- Study notes: the core abstraction is “translate SR bits <-> locked range,” then enforce monotonicity so a lock request cannot accidentally unlock other regions and vice versa.

## `sources/bpf-next/drivers/mtd/spi-nor/sysfs.c`
- Purpose: exports small SPI-NOR identification metadata and raw SFDP contents through sysfs.
- Important symbols: read-only text attributes `manufacturer`, `partname`, `jedec_id`; binary attribute `sfdp`; visibility callbacks `spi_nor_sysfs_is_visible()` and `spi_nor_sysfs_is_bin_visible()` suppress files when backing data is absent.
- Dependencies: walks from `struct device` -> `spi_device` -> `spi_mem` -> `spi_nor`; uses standard sysfs helpers like `sysfs_emit()` and `memory_read_from_buffer()`.
- Integration role: `spi_nor_sysfs_groups[]` is the exported attribute-group array consumed by the SPI-NOR device registration path elsewhere in the subsystem.
- Risks: `sfdp_read()` assumes `nor->sfdp` exists because visibility gating hid the file; this is normal sysfs usage but worth remembering if the group is ever reused differently.
- Study notes: this file is intentionally thin; it is a good map of which runtime identification fields the subsystem considers stable enough to publish.

## `sources/bpf-next/drivers/mtd/spi-nor/winbond.c`
- Purpose: Winbond-specific SPI-NOR support, including SFDP fixups, multi-die readiness handling, extended-address-register quirks, and OTP wiring.
- Important symbols: `w25q128_post_bfpt_fixups()` corrects clone size misreporting; `w25q256_post_bfpt_fixups()` infers 4-byte opcode support from SFDP revision; `winbond_nor_select_die()` and `winbond_nor_multi_die_ready()` serialize readiness checks per die; `winbond_nor_set_4byte_addr_mode()` clears EAR when leaving 4-byte mode.
- Dependencies: built on generic core helpers for SPI memory ops, status polling, OTP backends, and SFDP fixup plumbing.
- Integration role: `winbond_nor_parts[]` binds particular IDs to fixups/flags/OTP layout, while `winbond_nor_late_init()` installs a vendor `set_4byte_addr_mode` for all Winbond parts to preserve safe exit behavior.
- Risks: several behaviors are inferred from SFDP version or known silicon quirks despite JEDEC ID reuse. Multi-die support derives `n_dice` from total size, so it is tuned to known families rather than a generic discovery mechanism.
- Study notes: this file shows how vendor code compensates for ID aliasing and under-described hardware without changing the generic SPI-NOR core contract.

## `sources/bpf-next/drivers/mtd/spi-nor/xmc.c`
- Purpose: minimal XMC manufacturer table with no custom behavior beyond part identification and capability flags.
- Important symbols: `xmc_nor_parts[]` lists `XM25QH64A` and `XM25QH128A`; `spi_nor_xmc` exposes the manufacturer descriptor.
- Dependencies: only the generic SPI-NOR part/flag definitions from `linux/mtd/spi-nor.h` and `core.h`.
- Integration role: lets the common SPI-NOR probe path match these JEDEC IDs and apply generic 4K erase/dual/quad-read behavior.
- Risks: no fixups are present, so correctness depends entirely on the generic core and the static part descriptors being sufficient.
- Study notes: useful as a baseline example of a “table-only” manufacturer backend.

## `sources/bpf-next/drivers/mtd/ssfdc.c`
- Purpose: read-only Flash Translation Layer for SSFDC/SmartMedia cards on top of raw NAND MTD, exposing them as block-translation devices.
- Important symbols: `struct ssfdcr_record` stores block-translation state; `get_valid_cis_sector()` detects SSFDC formatting from the CIS/IDI signature; `get_logical_address()` parses/parity-checks logical block numbers from OOB; `build_logical_block_map()` constructs the logical-to-physical block map; `ssfdcr_readsect()` serves sector reads through `mtd_blktrans`.
- Dependencies: uses raw MTD/NAND interfaces (`mtd_read`, `mtd_read_oob`, `mtd_block_isbad`) and the `mtd_blktrans` framework for block emulation.
- Integration role: module init registers `ssfdcr_tr`; `ssfdcr_add_mtd()` auto-detects eligible NAND devices and creates a read-only block device with synthesized CHS geometry.
- Risks: the format logic is old and narrow. The `get_valid_cis_sector()` loop comment says “first GOOD block,” but the code reads only when `mtd_block_isbad()` is true, which looks suspicious and is worth validating. Mapping assumes fixed SmartMedia geometry constants and OOB layout.
- Study notes: read path is simple once the map exists; most complexity is in SmartMedia metadata decoding from OOB and deriving a DOS-like geometry.

## `sources/bpf-next/drivers/mtd/tests/Makefile`
- Purpose: Kbuild manifest for optional MTD test modules under `CONFIG_MTD_TESTS`.
- Important symbols/configuration: every test is gated by `obj-$(CONFIG_MTD_TESTS)`; shared helper object `mtd_test.o` is linked into most modules; per-module `*-objs` lines define the translation-unit composition.
- Dependencies: depends on the kernel build system and the corresponding `.c` files in this directory.
- Integration role: selecting `CONFIG_MTD_TESTS` builds destructive and diagnostic test modules for NAND/MTD behavior, OOB, speed, torture, ECC, and bit-error handling.
- Risks: the Makefile itself is simple, but it wires in modules that can erase or wear media; enabling the config in production kernels changes the available attack/test surface.
- Study notes: `mtd_nandecctest.o` is unusual here because it is listed directly without a dedicated `-objs` line; it is a single-source module.

## `sources/bpf-next/drivers/mtd/tests/mtd_nandecctest.c`
- Purpose: self-contained test module for software Hamming NAND ECC correction/detection logic, without touching a real MTD device.
- Important symbols: `struct nand_ecc_test` pairs corruption generators with verification functions; helper pairs inject single/double-bit errors into data or ECC; `nand_ecc_test_run()` executes the test matrix for 256-byte and 512-byte blocks.
- Dependencies: compiled behavior is gated by `CONFIG_MTD_RAW_NAND`; uses `linux/mtd/nand-ecc-sw-hamming.h` and the local `mtd_test_relax()` helper.
- Integration role: validates ECC library semantics rather than driver I/O. It checks expected return codes: `0` for no error, `1` for correctable single-bit error, `-EBADMSG` for uncorrectable cases.
- Risks: randomized corruption means failures are data-dependent, though the test space is still bounded. Big-endian handling is explicit via `__change_bit_le`, which is a notable portability detail.
- Study notes: this file is a clean reference for expected software-Hamming API contracts and for the significance of “smart media order” via `CONFIG_MTD_NAND_ECC_SW_HAMMING_SMC`.

## `sources/bpf-next/drivers/mtd/tests/mtd_test.c`
- Purpose: shared helper implementations for test modules: erase one block, scan bad blocks, erase good blocks, and thin read/write wrappers.
- Important symbols: `mtdtest_erase_eraseblock()`, `mtdtest_scan_for_bad_eraseblocks()`, `mtdtest_erase_good_eraseblocks()`, `mtdtest_read()`, `mtdtest_write()`.
- Dependencies: generic MTD APIs and scheduler helpers; exported with `EXPORT_SYMBOL_GPL` for other test modules.
- Integration role: centralizes repetitive safety/error handling so the higher-level tests can focus on patterns and sequencing.
- Risks: the wrappers are intentionally simple and destructive. `mtdtest_read()` treats corrected ECC bitflips as success, which is appropriate for many tests but hides marginal-media conditions unless a caller inspects stats separately.
- Study notes: this is the common substrate for almost every module in `drivers/mtd/tests/`.

## `sources/bpf-next/drivers/mtd/tests/mtd_test.h`
- Purpose: shared header for the MTD test helpers.
- Important symbols: `mtdtest_relax()` combines `cond_resched()` with signal-aware early abort, returning `-EINTR`; function declarations for erase/read/write helpers.
- Dependencies: `linux/mtd/mtd.h` and `linux/sched/signal.h`.
- Integration role: standardizes long-running test loops so modules yield CPU and stop cleanly on pending signals.
- Risks: none substantial; behavior is deliberately minimal.
- Study notes: `mtdtest_relax()` is the main contract test modules rely on for cooperative cancellation.

## `sources/bpf-next/drivers/mtd/tests/nandbiterrs.c`
- Purpose: NAND ECC/controller stress test that measures recovery from increasing bit errors, either by deliberate bit clearing or repeated overwrites.
- Important symbols/configuration: module params `dev`, `page_offset`, `seed`, `mode`; `incremental_errors_test()` adds one cleared bit per subpage each round; `overwrite_test()` repeatedly rewrites the same page and records corrected-error histograms; `read_page()` derives corrected-bit counts from `mtd->ecc_stats`.
- Dependencies: raw NAND-capable MTD, helper APIs from `mtd_test.h`, and direct OOB/raw-write operations for the overwrite path.
- Integration role: exercises the full stack from NAND physics/controller ECC through MTD error reporting, unlike `mtd_nandecctest.c` which only checks the software ECC library.
- Risks: destructive to the chosen eraseblock, assumes page/subpage geometry is meaningful, and relies on `mtd->ecc_stats.corrected` deltas for reporting. It intentionally leaves the block unerased on failure for postmortem.
- Study notes: the two modes separate controller-capability testing (`mode=0`) from flash-endurance/real-world degradation probing (`mode=1`).

## `sources/bpf-next/drivers/mtd/tests/oobtest.c`
- Purpose: verifies OOB read/write behavior, offsets, lengths, boundary checks, and cross-page/block OOB access on NAND MTD devices.
- Important symbols/configuration: module params `dev` and `bitflip_limit`; test phases in `mtd_oobtest_init()` cover whole-device OOB writes, block-at-once reads, varying offsets/lengths, out-of-range access rejection, and accesses spanning block boundaries.
- Dependencies: NAND MTD with `mtd->oobavail`, `mtd_write_oob()`, `mtd_read_oob()`, pseudo-random generators, and shared test helpers.
- Integration role: validates driver/controller handling of `MTD_OPS_AUTO_OOB` semantics and error boundaries.
- Risks: destructive to the whole selected device. Verification tolerates up to `bitflip_limit` bit differences per page, so results depend on configured tolerance. Cross-boundary assumptions are specific to drivers supporting multi-page OOB operations as issued here.
- Study notes: this file is useful for understanding the difference between partial OOB access and full `oobavail` verification, including the expectation that untouched OOB bytes remain `0xff`.

## `sources/bpf-next/drivers/mtd/tests/pagetest.c`
- Purpose: tests NAND page-level read/write integrity across eraseblocks plus several “cross-talk” style scenarios.
- Important symbols/configuration: `write_eraseblock()` fills an eraseblock with pseudo-random data; `verify_eraseblock()` reads two pages at a time to catch boundary issues; `crosstest()`, `erasecrosstest()`, and `erasetest()` probe page-buffer/dataRAM contamination and erase correctness.
- Dependencies: NAND MTD geometry, shared helpers, and pseudo-random data generation.
- Integration role: end-to-end validation of page programming and reading, including subtle controller state issues rather than only simple round-trip integrity.
- Risks: destructive to the whole target device. Several tests assume at least one or two good eraseblocks and depend on data reproducibility from the PRNG seed.
- Study notes: `verify_eraseblock()` deliberately performs unrelated reads before the target read, indicating this module is also hunting controller/cache state leakage bugs.

## `sources/bpf-next/drivers/mtd/tests/readtest.c`
- Purpose: simple read-only exerciser that walks all eraseblocks page by page and optionally dumps failing data/OOB.
- Important symbols/configuration: module param `dev`; `read_eraseblock_by_page()` reads main data and OOB separately; `dump_eraseblock()` emits full data and OOB dumps on failure.
- Dependencies: generic MTD, OOB APIs, and shared helper functions.
- Integration role: lightweight diagnostic for read-path correctness and for catching pages/OOB that trigger errors without modifying the medium.
- Risks: large dumps on failures can be noisy. For non-NAND devices it assumes a 512-byte page size when `writesize == 1`, which is a pragmatic fallback rather than a real hardware fact.
- Study notes: this is the least invasive of the big MTD tests and a reasonable first check before destructive tests.

## `sources/bpf-next/drivers/mtd/tests/speedtest.c`
- Purpose: benchmarks eraseblock/page read-write throughput and erase throughput for an MTD device.
- Important symbols/configuration: module params `dev` and optional `count`; timed workloads cover eraseblock I/O, page I/O, 2-page I/O, single-block erase, and multi-block erase via `multiblock_erase()`.
- Dependencies: MTD I/O and erase APIs, `ktime`, random-fill for write buffers, shared helper utilities.
- Integration role: performance characterization module; it also exercises different access granularities that can expose controller path differences.
- Risks: destructive to the tested range. Reported KiB/s is based on count of good eraseblocks, so comparisons across runs depend on bad-block distribution and `count`.
- Study notes: the code distinguishes page-size fallback for non-NAND and computes speed from elapsed microseconds over total good-eraseblock data size.

## `sources/bpf-next/drivers/mtd/tests/stresstest.c`
- Purpose: performs randomized reads, writes, and erases over a device for many iterations.
- Important symbols/configuration: module params `dev` and `count`; `rand_eb()`, `rand_offs()`, `rand_len()` choose operations; `offsets[]` tracks next write position per eraseblock and triggers erasure when a block fills.
- Dependencies: MTD APIs, `vmalloc` for 2-eraseblock buffers, shared helpers, random number generation.
- Integration role: broad stress coverage for address calculations, cross-eraseblock writes, erase sequencing, and read/write interleaving.
- Risks: destructive and intentionally non-deterministic. It assumes at least two eraseblocks and uses simplified state tracking rather than full content verification, so it is more a robustness/stability test than a strict integrity proof.
- Study notes: writes are rounded to page size and can span into the next eraseblock if that neighbor is usable and re-erased first.

## `sources/bpf-next/drivers/mtd/tests/subpagetest.c`
- Purpose: tests NAND subpage programming/reading behavior, including repeated variable-length subpage writes.
- Important symbols/configuration: `subpgsize = writesize >> subpage_sft`; `write_eraseblock()` writes two subpages; `write_eraseblock2()` writes growing multiples of the subpage size; `verify_eraseblock_ff()` checks erased blocks return `0xff`.
- Dependencies: NAND MTD with meaningful `subpage_sft`, direct `mtd_read/mtd_write`, PRNG, and shared helpers.
- Integration role: validates drivers that expose smaller-than-page write granularity and proper ECC/readback behavior for those accesses.
- Risks: destructive to the whole device and strongly NAND-specific. Bitflip-corrected reads are logged but accepted, which is reasonable for NAND but can mask degrading media.
- Study notes: the second phase is useful because it probes many subpage-aligned lengths, not just single-subpage writes.

## `sources/bpf-next/drivers/mtd/tests/torturetest.c`
- Purpose: aggressive erase/program endurance test for a chosen eraseblock range, optionally verifying each cycle.
- Important symbols/configuration: module params `eb`, `ebcnt`, `pgcnt`, `dev`, `gran`, `check`, `cycles_count`; patterns `patt_5A5`, `patt_A5A`, `patt_FF`; `check_eraseblock()` retries failed reads up to `RETRIES`; `report_corrupt()` prints detailed byte/bit diffs.
- Dependencies: MTD erase/write/read APIs, shared helpers, `ktime` for periodic progress timing.
- Integration role: long-run wear test and corruption detector for erase/program stability across repeated cycles.
- Risks: highest-impact test in this set; it is explicitly designed to wear flash. It can run indefinitely if `cycles_count` is unset. Verification reads only the configured tail pages when `pgcnt` is limited.
- Study notes: the alternating 0x55/0xAA per-page patterns are meant to stress different bit patterns and make data corruption visually diagnosable.

## `sources/bpf-next/drivers/mtd/ubi/Kconfig`
- Purpose: configuration surface for UBI core and optional UBI-related drivers/features.
- Important symbols/configuration: `MTD_UBI` main tristate; tunables `MTD_UBI_WL_THRESHOLD` and `MTD_UBI_BEB_LIMIT`; optional `MTD_UBI_FASTMAP`, `MTD_UBI_GLUEBI`, `MTD_UBI_BLOCK`, `MTD_UBI_FAULT_INJECTION`, `MTD_UBI_NVMEM`.
- Dependencies: selects `CRC32`; feature-specific deps include `BLOCK`, `FAULT_INJECTION_DEBUG_FS`, and `NVMEM`.
- Integration role: defines which UBI source files are compiled and which runtime behaviors are enabled, especially fast attach, block-device exposure, and extra integration drivers.
- Risks: several options materially change on-flash or runtime behavior. `FASTMAP` is marked experimental in the help text; `BLOCK` is read-only by design; `BEB_LIMIT` and wear-level threshold affect space reservation and lifetime behavior.
- Study notes: this file is the policy/control plane; it explains why optional objects appear in the UBI Makefile.

## `sources/bpf-next/drivers/mtd/ubi/Makefile`
- Purpose: Kbuild composition for UBI core and optional companion drivers.
- Important symbols/configuration: `ubi-y` lists the core object set; `ubi-$(CONFIG_MTD_UBI_FASTMAP)` and `ubi-$(CONFIG_MTD_UBI_BLOCK)` append optional core-integrated features; separate modules/objects are built for `gluebi` and `nvmem`.
- Dependencies: driven directly by the Kconfig symbols from `ubi/Kconfig`.
- Integration role: controls linkage shape: the main `ubi.o` is an aggregate object, while `gluebi.o` and `nvmem.o` are separate build outputs.
- Risks: none in the file itself; it is a concise manifest.
- Study notes: `block.o` is linked into `ubi.o` rather than built standalone, matching the Kconfig help that says block support is built into the UBI driver.

## `sources/bpf-next/drivers/mtd/ubi/attach.c`
- Purpose: implements UBI attach-time scanning and reconstruction of on-flash state: volumes, logical eraseblocks, free/erase/corrupt lists, fastmap handling, and final handoff to volume-table, wear-leveling, and EBA initialization.
- Important symbols: `struct ubi_attach_info` is populated through RB trees of `ubi_ainf_volume` and `ubi_ainf_peb`; `find_or_add_av()` and `ubi_add_to_av()` build volume/LEB state; `scan_peb()` is the core state machine for EC/VID header analysis; `ubi_compare_lebs()` resolves duplicate LEB copies by sequence number and data CRC; `late_analysis()` decides whether the medium is empty or too corrupted; `ubi_attach()` orchestrates fastmap/full-scan and downstream init.
- Dependencies: deep UBI core dependencies from `ubi.h` and media I/O helpers: EC/VID read/write, CRC32, RB trees, lists, slab caches, and optional fastmap code behind `CONFIG_MTD_UBI_FASTMAP`.
- Integration role: this is the entry path for attaching an MTD device as a UBI device. Its output is consumed immediately by `ubi_read_volume_table()`, `ubi_wl_init()`, and `ubi_eba_init()`.
- Risks: this file encodes UBI’s most critical recovery heuristics. Corruption classification distinguishes power-cut artifacts from unexpected corruption by reading data contents and ECC behavior; wrong classification can cost capacity or preserve garbage. Sequence-number and copy-flag handling are central to correctness after unclean shutdowns.
- Study notes: read it as three layers: data structures/build helpers, per-PEB scan logic, then attach orchestration. The comments are unusually important because the code’s policy choices are subtle and failure-mode driven.

## `sources/bpf-next/drivers/mtd/ubi/block.c`
- Purpose: exposes read-only block devices backed 1:1 by UBI volumes, with both boot-time `ubi.block=` parameter support and runtime notifier-driven create/remove/resize.
- Important symbols/configuration: `struct ubiblock` holds the open volume descriptor, blk-mq state, and disk metadata; `ubiblock_set_param()` parses `block=<path|ubi,vol_id|ubi,name>`; `ubiblock_read()` maps sector requests into one or more UBI LEB reads; `ubiblock_create()`, `ubiblock_remove()`, `ubiblock_resize()` manage block devices; `ubiblock_notifier` tracks UBI volume lifecycle events.
- Dependencies: UBI volume APIs (`ubi_open_volume`, `ubi_read_sg`, notifier registration), block layer APIs (`blk_mq`, `gendisk`, `idr`), and kernel parameter parsing.
- Integration role: this is the implementation behind `CONFIG_MTD_UBI_BLOCK`, turning read-only UBI volumes into block devices suitable for filesystems like squashfs/ext4-ro.
- Risks: strictly read-only by design; non-read requests are rejected in `ubiblock_queue_rq()`. Capacity is truncated to 512-byte sectors, with any tail bytes ignored and logged. Device lifetime is concurrency-sensitive, so `devices_mutex` plus per-device `dev_mutex` are critical.
- Study notes: the translation is intentionally simple: block sector -> byte offset -> `(LEB, offset)` inside the volume. The notifier path is how boot-time and runtime volume management stay consistent.
