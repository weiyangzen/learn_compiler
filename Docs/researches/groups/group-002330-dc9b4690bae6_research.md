## `sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0020.c`
- Purpose: MTD chip driver for CFI command set `0x0020` (ST Advanced Architecture), implementing NOR read/write/erase/lock/unlock/suspend/resume on top of `map_info`/`cfi_private`.
- Important symbols: `cfi_cmdset_0020()` reads the ST extended query table and seeds per-chip timing defaults; `cfi_staa_setup()` builds `mtd_info` and erase-region geometry; core per-operation helpers are `do_read_onechip()`, `do_write_buffer()`, `do_erase_oneblock()`, `do_lock_oneblock()`, and `do_unlock_oneblock()`.
- Dependencies: heavy use of `linux/mtd/cfi.h` geometry helpers/macros (`CMD`, `cfi_interleave`, `map_word_*`, `cfi_read_pri`), `flchip` state machine fields, waitqueues, mutexes, and MTD core callbacks.
- Integration role: this is the command-set backend selected by generic probe code when `P_ID_ST_ADV` is discovered; it attaches itself to `map->fldrv`, exports `cfi_cmdset_0020`, and fills `mtd_info` ops for higher MTD layers.
- Risks and study notes: state transitions are subtle and polling-based, especially erase-suspend during reads; `cfi_staa_unlock()` only unlocks one block and ignores `len`, unlike `cfi_staa_lock()`; `cfi_staa_writev()`’s final short flush checks `thislen != ECCBUF_SIZE` even though it writes `buflen`, which looks inconsistent; `cfi_staa_destroy()` frees `cfi` and `cmdset_priv` but not `mtd->eraseregions`, so the region array’s lifetime is worth tracing.

## `sources/bpf-next/drivers/mtd/chips/cfi_probe.c`
- Purpose: generic CFI probe implementation that enters query mode, reads the CFI table, discovers manufacturer/device IDs, and detects aliased chips across a mapped NOR window.
- Important symbols: `cfi_probe_chip()` performs per-base probing and alias checks; `cfi_chip_setup()` allocates/populates `struct cfi_ident`; `cfi_early_fixup()` applies pre-MTD geometry corrections; `fixup_s70gl02gs_chips()` rewrites bad CFI geometry for a specific AMD/Spansion part.
- Dependencies: `linux/mtd/xip.h` for XIP-safe query-mode entry/exit, `cfi_qry_mode_on/off`, `cfi_send_gen_cmd`, `cfi_read_query*`, and `mtd_do_chip_probe()` from `gen_probe.c`.
- Integration role: registered as chip driver `"cfi_probe"`; it is the front door for CFI-compliant maps and hands the populated `cfi_private` to command-set-specific drivers later.
- Risks and study notes: alias detection is heuristic and explicitly admits false positives if flash data happens to resemble `QRY`; the early-fixup table can change chip geometry before multi-chip detection, so it materially affects `chipshift` and `numchips`; the XIP wrappers are important if execution-in-place is enabled.

## `sources/bpf-next/drivers/mtd/chips/cfi_util.c`
- Purpose: shared CFI utility layer for command encoding, query-mode entry/exit, primary-table reads, delay handling, and region-wise callbacks independent of a specific command set.
- Important symbols: `cfi_udelay()`, `cfi_build_cmd_addr()`, `cfi_build_cmd()`, `cfi_merge_status()`, `cfi_send_gen_cmd()`, `cfi_qry_mode_on/off()`, `cfi_read_pri()`, `cfi_fixup()`, and `cfi_varsize_frob()`.
- Dependencies: central `map_info`/`cfi_private` geometry fields (`bankwidth`, `interleave`, `device_type`), endian helpers (`cpu_to_cfi16/32`, `cfi16_to_cpu`, `cfi32_to_cpu`), and generic MTD erase-region metadata.
- Integration role: these helpers are used by both probe-time code and command-set implementations; `cfi_varsize_frob()` is the shared “iterate aligned variable-size regions” primitive used by lock/frob helpers such as `fwh_lock.h`.
- Risks and study notes: much of the correctness depends on bus-width/interleave math, so `chip_mode` and `chips_per_word` are the key study points; `cfi_qry_mode_on()` tries multiple vendor-specific sequences, which is compatibility logic rather than strict spec logic; `cfi_qry_mode_off()` contains a hardcoded ST M29W128G reset quirk.

## `sources/bpf-next/drivers/mtd/chips/chipreg.c`
- Purpose: global registry for `mtd_chip_driver` instances plus common map-driver probe/destruction helpers.
- Important symbols: `register_mtd_chip_driver()`, `unregister_mtd_chip_driver()`, `do_map_probe()`, and `map_destroy()`.
- Dependencies: a global spinlock-protected linked list of chip drivers, Linux module refcounting (`try_module_get`, `module_put`), and `request_module()` for lazy loading.
- Integration role: every map-style MTD driver registers here; callers use `do_map_probe("name", map)` to find or autoload a probe backend, and later `map_destroy()` to tear the resulting `mtd_info` down.
- Risks and study notes: there is no deduplication or ordering policy in the registry; lifetime rules are split between `drv->destroy`, `map_destroy()`, and the probe driver’s own module refcounting, so ownership of sub-allocations must be checked per backend.

## `sources/bpf-next/drivers/mtd/chips/fwh_lock.h`
- Purpose: firmware-hub-specific block lock/unlock helper, meant to override normal Intel-style lock callbacks for parts whose lock registers live outside the main flash array.
- Important symbols: `enum fwh_lock_state`, `struct fwh_xxlock_thunk`, `fwh_xxlock_oneblock()`, `fwh_lock_varsize()`, `fwh_unlock_varsize()`, and `fixup_use_fwh_lock()`.
- Dependencies: `cfi_varsize_frob()` for aligned block iteration plus generic `get_chip()/put_chip()` and `CMD()`/`map_write()` helpers from the CFI core.
- Integration role: this header is intended to be included by a command-set driver that can switch `mtd->_lock`/`_unlock` to these FWH handlers via `fixup_use_fwh_lock()`.
- Risks and study notes: comments explicitly say interleaved chips are untested and likely broken; address calculation subtracts `0x400000` from `chip->start`, so the helper refuses chips below that threshold and is tightly coupled to FWH register placement.

## `sources/bpf-next/drivers/mtd/chips/gen_probe.c`
- Purpose: generic chip-identification framework shared by CFI- and JEDEC-style probes, including interleave/device-width search, multi-chip discovery, and command-set dispatch.
- Important symbols: `mtd_do_chip_probe()`, `genprobe_ident_chips()`, `genprobe_new_chip()`, `check_cmd_set()`, and `cfi_cmdset_unknown()`.
- Dependencies: `chip_probe` callbacks, flexible allocation of `struct cfi_private` with per-chip `flchip` array, bitmap tracking of valid chip positions, and exported command-set entry points `cfi_cmdset_0001/0002/0020`.
- Integration role: this is the bridge between low-level chip-identification logic and command-set-specific MTD backends; both `cfi_probe.c` and `jedec_probe.c` call into it.
- Risks and study notes: `chipshift` is derived from `DevSize` and then widened by interleave, so it directly controls alias scanning and chip count; unsupported command sets fall back to dynamic symbol lookup/module loading, so feature availability depends on build config and module presence.

## `sources/bpf-next/drivers/mtd/chips/jedec_probe.c`
- Purpose: JEDEC/autoselect probe path for non-CFI flash, with a large static device table used to synthesize a CFI-like geometry description.
- Important symbols: `enum uaddr` and `unlock_addrs[]` encode unlock-address families; `struct amd_flash_info jedec_table[]` is the core part database; `jedec_match()`, `cfi_jedec_setup()`, and `jedec_probe_chip()` implement detection.
- Dependencies: CFI utility helpers for command/address building, `mtd_do_chip_probe()` from `gen_probe.c`, and page/bus geometry from `cfi_private`.
- Integration role: registered as `"jedec_probe"`; when a part is not CFI-capable, this path can still create `cfi_private`/`cfiq` state and then reuse the same command-set dispatch machinery as true CFI parts.
- Risks and study notes: detection is heuristic and table-driven, with many vendor quirks and several `FIXME` comments; unlock-address correctness is critical because the probe cycles through multiple candidates; alias checks mirror CFI logic but can still be fooled by data patterns that look like autoselect IDs.

## `sources/bpf-next/drivers/mtd/chips/map_absent.c`
- Purpose: placeholder chip driver that exposes an `MTD_ABSENT` device when no real chip is present, preserving expected device-node layout.
- Important symbols: `map_absent_probe()` builds the placeholder `mtd_info`; `_read`, `_write`, and `_erase` all return `-ENODEV`.
- Dependencies: only the generic map/chip-driver registration framework and MTD core types.
- Integration role: intended as a fallback after a real probe fails; comments show the expected `do_map_probe("map_absent", ...)` pattern.
- Risks and study notes: behavior is deliberately inert; the main point is that open/read/write/erase failures are runtime-visible rather than probe-time-visible.

## `sources/bpf-next/drivers/mtd/chips/map_ram.c`
- Purpose: simple map-backed RAM exposed through the MTD API.
- Important symbols: `map_ram_probe()`, `mapram_read()`, `mapram_write()`, `mapram_erase()`, `mapram_point()`, and `mapram_unpoint()`.
- Dependencies: `map_copy_from`, `map_copy_to`, `map_write`, and optional direct-XIP mapping via `map->virt`/`map->phys`.
- Integration role: registered as `"map_ram"`; it turns a memory-mapped RAM window into an `MTD_RAM` device with erase implemented as filling with `0xff`.
- Risks and study notes: the actual “is this really RAM?” probe writes are compiled out, so this backend trusts the caller; `erasesize` starts at `PAGE_SIZE` and is shifted down until it divides `size`, which is simple but non-descriptive.

## `sources/bpf-next/drivers/mtd/chips/map_rom.c`
- Purpose: simple read-only map-backed ROM MTD driver.
- Important symbols: `map_rom_probe()`, `maprom_read()`, `maprom_write()`, `maprom_erase()`, `maprom_point()`, and `default_erasesize()`.
- Dependencies: device tree property lookup (`erase-size`), direct mapping fields in `map_info`, and generic chip-driver registration.
- Integration role: registered as `"map_rom"` and exposes an `MTD_ROM` device with direct point/unpoint support.
- Risks and study notes: write and erase both hard-fail with `-EROFS`; the only configurable geometry is `erasesize`, optionally pulled from DT without local validation.

## `sources/bpf-next/drivers/mtd/devices/Kconfig`
- Purpose: Kconfig menu for self-contained MTD device drivers under `drivers/mtd/devices`.
- Important symbols/configuration: visible options include `MTD_DOCG3`, `MTD_SLRAM`, `MTD_PHRAM`, `MTD_MTDRAM`, `MTD_BLOCK2MTD`, `MTD_BCM47XXSFLASH`, `MTD_MCHP23K256`, `MTD_MCHP48L640`, `MTD_DATAFLASH`, `MTD_ST_SPI_FSM`, `MTD_POWERNV_FLASH`, and `MTD_INTEL_DG`; some have secondary knobs like `MTD_DATAFLASH_WRITE_VERIFY`, `PMC551` debug/bugfix flags, and BCH defaults gated by `MTD_DOCG3`.
- Dependencies: menu depends on `MTD!=n` and `HAS_IOMEM`; individual symbols add bus/arch dependencies such as `SPI_MASTER`, `PCI`, `BCMA_SFLASH`, `PPC_POWERNV`, or `AUXILIARY_BUS`.
- Integration role: controls which `.o` objects in the paired Makefile are built and which features are compiled into the kernel or modules.
- Risks and study notes: several drivers are architecture-limited or experimental; for this subset, `DOCG3` also selects BCH support, which matches the code’s hard dependency on BCH decoding.

## `sources/bpf-next/drivers/mtd/devices/Makefile`
- Purpose: build manifest mapping `CONFIG_MTD_*` symbols to object files in this directory.
- Important symbols/configuration: standard `obj-$(CONFIG_...) += file.o` lines for each device driver; `CFLAGS_docg3.o += -I$(src)` adds the local source directory to the include path.
- Dependencies: tightly paired with the Kconfig symbols above.
- Integration role: this is where the selected device drivers become part of the build; the extra `docg3` include path supports the local trace header/`define_trace` pattern in `docg3.h`.
- Risks and study notes: the Makefile is simple, but that extra `CFLAGS_docg3.o` is easy to miss when studying how `docg3.c` includes its own trace definitions.

## `sources/bpf-next/drivers/mtd/devices/bcm47xxsflash.c`
- Purpose: serial-flash MTD driver for BCMA-attached Broadcom/BCM47xx systems, supporting both ST-style and Atmel-style flash command sets through ChipCommon registers.
- Important symbols: `bcm47xxsflash_cmd()` and `bcm47xxsflash_poll()` abstract controller command execution; `bcm47xxsflash_erase/read/write` implement MTD ops; `bcm47xxsflash_write_st()` and `_write_at()` handle vendor-specific program flows; `bcm47xxsflash_bcma_probe()` sets up MMIO windowing and registers partitions via `"bcm47xxpart"`.
- Dependencies: BCMA ChipCommon register accessors, platform resources, MTD partition parsing, and constants from `bcm47xxsflash.h`.
- Integration role: platform driver `"bcma_sflash"` that fills an embedded `mtd_info` inside `struct bcm47xxsflash`.
- Risks and study notes: reads beyond the 16 MiB direct window fall back to byte-by-byte indirect access; cacheability of the mapped window is chip-revision dependent; `bcm47xxsflash_read()` returns `orig_len` instead of `0` on success, which looks inconsistent with normal MTD callback conventions and is worth checking against callers.

## `sources/bpf-next/drivers/mtd/devices/bcm47xxsflash.h`
- Purpose: private header for the BCM47xx serial flash driver.
- Important symbols: opcode definitions for ST and Atmel parts, status-bit masks, `enum bcm47xxsflash_type`, and `struct bcm47xxsflash` with function pointers for ChipCommon register I/O plus embedded `mtd_info`.
- Dependencies: Linux MTD core types and BCMA driver internals referenced via forward declaration.
- Integration role: shared constant/ABI surface between `bcm47xxsflash.c` and the BCMA/flash hardware interface.
- Risks and study notes: many opcodes are packed as controller-specific values rather than plain SPI opcodes, so they only make sense in the context of the BCMA flash-control registers.

## `sources/bpf-next/drivers/mtd/devices/block2mtd.c`
- Purpose: emulates an `MTD_RAM` device on top of a writable block device by manipulating the block device’s page cache.
- Important symbols: `struct block2mtd_dev`, `_block2mtd_read/write/erase`, `add_device()`, `block2mtd_setup2()`, and the `block2mtd=` module parameter parser.
- Dependencies: block layer file opens (`bdev_file_open_by_path`/early boot fallback), page-cache APIs, dirty-page writeback throttling, MTD registration, and late initcall/module-exit lifecycle.
- Integration role: user-configurable bridge for testing MTD-aware filesystems/tools on ordinary block devices; it registers one or more synthetic MTDs at runtime.
- Risks and study notes: semantics are RAM-like, not NOR/NAND-like; writes and erases mutate cached pages and rely on later block sync, so power-failure behavior is not flash-like; the comment mentions a timeout parameter, but the current parser only accepts up to three comma-separated fields (`dev`, optional erase size, optional label), so the interface/comments are slightly out of sync.

## `sources/bpf-next/drivers/mtd/devices/docg3.c`
- Purpose: full MTD/NAND-style driver for M-Systems DiskOnChip G3, including page/plane addressing, hardware Hamming+BCH ECC, bad-block-table loading, OOB handling, sysfs protection-key access, and debugfs register inspection.
- Important symbols: `reliable_mode` module parameter changes flash mode and effective geometry; low-level command helpers are `doc_flash_*`, `doc_delay()`, `doc_read_seek()`, and `doc_write_seek()`; data-path entry points are `doc_read_oob()`, `doc_write_oob()`, `doc_erase()`, and `doc_block_isbad()`; probe/lifecycle is `doc_probe_device()`, `docg3_probe()`, `docg3_suspend()`, and `docg3_resume()`.
- Dependencies: register/layout definitions from `docg3.h`, BCH library (`bch_decode`), MTD OOB layout APIs, partition parsing (`cmdlinepart`, `saftlpart`), debugfs, sysfs, tracepoints, and platform-device I/O mapping.
- Integration role: platform driver `"docg3"` that can manage a cascade of up to four “floors”, each exposed as its own `mtd_info`, with one shared BCH engine and lock in `struct docg3_cascade`.
- Risks and study notes: the code explicitly relies on reverse-engineered timing/behavior and assumes a 16-bit bus; `doc_backup_oob()` stores pending OOB state separately from page data and the file comment admits concurrent writers can corrupt that association; the most visible bug in this prompt is probe-time BBT allocation order: `doc_probe_device()` allocates `docg3->bbt` using `docg3->max_block` before `doc_set_driver_info()` sets `max_block`, so the buffer is sized from zero-initialized state and then `doc_reload_bbt()` reads many more pages into it.

## `sources/bpf-next/drivers/mtd/devices/docg3.h`
- Purpose: private hardware-definition header for DiskOnChip G3, including flash layout, ECC constants, register offsets, command/sequence opcodes, status bits, private structs, and tracepoint definition.
- Important symbols: geometry/layout macros like `DOC_LAYOUT_PAGE_SIZE`, `DOC_LAYOUT_OOB_SIZE`, `DOC_LAYOUT_BLOCK_SIZE`, BCH parameters (`DOC_ECC_BCH_*`), register/command constants, `struct docg3_cascade`, `struct docg3`, and `TRACE_EVENT(docg3_io, ...)`.
- Dependencies: MTD core types and Linux tracepoint infrastructure; build also depends on the Makefile’s extra include path so `TRACE_INCLUDE_FILE docg3` resolves correctly.
- Integration role: every docg3 source path uses this header as the authoritative ABI for register programming and page/OOB layout.
- Risks and study notes: this file captures many magic constants from undocumented hardware, so it is the right place to study plane/page/block mapping and ECC coverage; any silicon/layout variation would ripple through nearly every command and offset calculation.

## `sources/bpf-next/drivers/mtd/devices/mchp23k256.c`
- Purpose: MTD wrapper for Microchip 23K256/23LCV1024 SPI SRAM devices.
- Important symbols: `struct mchp23_caps` selects address width and total size; `mchp23k256_addr2cmd()` and `mchp23k256_cmdsz()` build commands; `mchp23k256_set_mode()` switches the chip into sequential-access mode; `mchp23k256_read()`/`write()` are the MTD ops.
- Dependencies: SPI core, optional DT match data or SPI ID table, optional `flash_platform_data` partitions, and an internal mutex to serialize SPI messages.
- Integration role: registers as an `MTD_RAM` device with no erase callback, suitable for partitioning through MTD infrastructure despite being SRAM.
- Risks and study notes: bounds enforcement is largely delegated to MTD core/users; sequential mode is required so reads/writes can span the entire SRAM in one operation; the only device differences in this file are size and address width.

## `sources/bpf-next/drivers/mtd/devices/mchp48l640.c`
- Purpose: MTD driver for Microchip 48L640 SPI EERAM and a Fujitsu MB85RS128TY-compatible variant, both exposed as RAM-like MTDs.
- Important symbols: `struct mchp48_caps` carries size, page size, and `auto_disable_wel`; core helpers are `mchp48l640_read_status()`, `mchp48l640_waitforbit()`, `mchp48l640_write_prepare()`, `mchp48l640_set_mode()`, and page-chunked `mchp48l640_read_page()`/`write_page()`.
- Dependencies: SPI core, DT/SPI ID matching, optional `flash_platform_data` partitions, and per-device locking around command transactions.
- Integration role: probe selects a capability profile, sets continuous/PRO mode, and registers an `MTD_RAM` with `writesize` equal to the hardware page size.
- Risks and study notes: the file comment says multi-page continuous reads/writes return wrong data in practice, so the public read/write paths deliberately chunk by page size; behavior differs by caps because some parts auto-clear WEL and others require explicit `WRDI`, making `auto_disable_wel` central to correct write completion handling.
