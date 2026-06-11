## `sources/bpf-next/drivers/mtd/maps/sa1100-flash.c`
- Purpose: platform MTD map driver for SA11x0 boards; it discovers one or more flash resources from a `platform_device`, probes each bank, optionally concatenates them, and registers partitions via `"cmdlinepart"`/`"RedBoot"`.
- Key symbols/config: `sa_subdev_info` and `sa_info` track per-bank `map_info`/`mtd_info`; `sa1100_set_vpp()` reference-counts VPP toggling under `sa1100_vpp_lock`; `sa1100_probe_subdev()` derives `bankwidth` from `MSC0` for `SA1100_CS0_PHYS`/`SA1100_CS1_PHYS`; `sa1100_setup_mtd()` uses `kzalloc_flex()` and `mtd_concat_create()`.
- Dependencies/integration/risk: depends on ARM SA1100 platform data (`struct flash_platform_data`, `set_vpp`, `init`, `exit`) plus generic MTD map/concat APIs; integrates as `platform_driver` `"sa1100-mtd"`. Risk areas are board-specific bankwidth assumptions, global VPP refcount across all subdevices, and `sa1100_mtd_probe()` ignoring the return value of `mtd_device_parse_register()`.

## `sources/bpf-next/drivers/mtd/maps/sbc_gxx.c`
- Purpose: map driver for Arcom SBC-GXx boards with a 16 KiB flash window and page-select I/O ports; exposes one flash chip as three fixed partitions.
- Key symbols/config: `WINDOW_SHIFT/WINDOW_LENGTH/WINDOW_MASK`, `PAGE_IO`, and `DEVICE_ENABLE` describe the hardware window; `sbc_gxx_page()` pages the window; custom `read8`/`write8`/`copy_from`/`copy_to` methods lock `sbc_gxx_spin`; `partition_info[]` defines boot/data/app regions.
- Dependencies/integration/risk: depends on direct port I/O (`outw`) plus MTD `map_info` callbacks and `do_map_probe("cfi_probe")`; registers partitions directly with `mtd_device_register()`. Study note: all access is serialized around a global current-page cache (`page_in_window`), so correctness depends on that lock discipline; registration return values are not checked.

## `sources/bpf-next/drivers/mtd/maps/sc520cdp.c`
- Purpose: map driver for AMD SC520 CDP flash banks; probes two 32-bit ROM banks and one 8-bit DIL flash, and concatenates the first two into one virtual MTD when present.
- Key symbols/config: `REPROGRAM_PAR` is enabled by default and rewrites MMCR PAR registers so the flashes appear at saner physical addresses; `sc520cdp_map[]` describes the three windows; probing falls back through `"cfi_probe"`, `"jedec_probe"`, then `"map_rom"`.
- Dependencies/integration/risk: depends on SC520 MMCR/PAR layout knowledge, raw `ioremap()` access, and `mtd_concat_create()`. Main risk is discovery/concatenation fragility: `devices_found >= 2` triggers concatenation of `mymtd[0]` and `mymtd[1]` specifically, even if the two found devices were not those slots.

## `sources/bpf-next/drivers/mtd/maps/scb2_flash.c`
- Purpose: PCI-attached BIOS flash driver for Intel SCB2 boards via the ServerWorks CSB5 southbridge.
- Key symbols/config: `scb2_flash_probe()` enables flash decode via PCI config register `CSB5_FCR`; `scb2_fixup_mtd()` rewrites size/erase geometry because the board wires a 16-bit chip through an 8-bit-visible, high-address-biased window; it requires `CFI_INTERFACE_X16_ASYNC`.
- Dependencies/integration/risk: depends on PCI config space, `request_mem_region()`/`ioremap()`, CFI structures (`struct cfi_private`), and generic MTD map probing. Risks are hardware-specific geometry surgery, continuing after ROM window reservation failure, and a suspicious cleanup path that calls `mtd_device_unregister()` on probe-fixup failure before the device was ever registered.

## `sources/bpf-next/drivers/mtd/maps/scx200_docflash.c`
- Purpose: National Semiconductor SCx200 DOCCS flash map driver with either auto-probed existing mapping or driver-programmed mapping.
- Key symbols/config: module params `probe`, `size`, `width`, and `flashtype`; `docmem` tracks the reserved memory resource; `partition_info[]` builds boot/BIOS/filesystem regions, with the last two partition boundaries derived from probed flash size.
- Dependencies/integration/risk: depends on SCx200 config-block helpers (`scx200_cb_present`, `scx200_cb_base`, DOCCS/PMR registers), PCI config access, and generic map probing. Major risk: in the non-`probe` path, `pci_dev_put(bridge)` is called before later `pci_write_config_dword()` calls still use `bridge`, which is a clear lifetime bug in the visible code.

## `sources/bpf-next/drivers/mtd/maps/solutionengine.c`
- Purpose: very small board map driver for Hitachi Solution Engine-style systems; probes flash and EPROM at two possible fixed locations and swaps addresses if needed.
- Key symbols/config: `soleng_flash_map` and `soleng_eprom_map` are fixed 4 MiB, 32-bit maps using SH `P1SEGADDR`/`P2SEGADDR`; flash uses `"cfi_probe"`, EPROM uses `"map_rom"`; flash partitions come from `"RedBoot"` or `"cmdlinepart"`.
- Dependencies/integration/risk: depends on architecture direct-mapped segments instead of `ioremap()`, and on MTD probe/register helpers. Study note: there is no dynamic resource discovery or reservation; the entire driver is a board-layout assumption wrapper.

## `sources/bpf-next/drivers/mtd/maps/sun_uflash.c`
- Purpose: Open Firmware/platform driver for Sun user-programmable flash devices, explicitly excluding non-user OBP flash.
- Key symbols/config: requires OF node name `"flashprom"` and property `"user"`; `uflash_devinit()` copies `uflash_map_templ`, sizes from `resource[0]`, optionally uses OF `"model"` as the MTD name, and probes with `"cfi_probe"`.
- Dependencies/integration/risk: depends on OF resource layout, `of_ioremap()`, and the platform bus. Risks: direct indexing into `op->resource[0/1]` assumes resource shape, `resource[1].flags` is treated as a non-CFI discriminator, and `mtd_device_register()` errors are ignored.

## `sources/bpf-next/drivers/mtd/maps/ts5500_flash.c`
- Purpose: fixed-window flash map driver for the TS-5500 board, exporting BIOS and two resident flash disk regions as partitions.
- Key symbols/config: `ts5500_map` hard-codes a 2 MiB, 8-bit window at `0x09400000`; probe order is `"jedec_probe"` then `"map_rom"`; `ts5500_partitions[]` defines `Drive A`, `BIOS`, and `Drive B`.
- Dependencies/integration/risk: depends only on `ioremap()`, MTD map probing, and static partition registration. Risk is simplicity: no memory-region reservation, no parser-based partitioning, and no error handling around `mtd_device_register()`.

## `sources/bpf-next/drivers/mtd/maps/tsunami_flash.c`
- Purpose: Alpha Tsunami TIG-bus flash driver with custom byte-oriented accessors.
- Key symbols/config: `tsunami_flash_read8()`/`write8()` and copy helpers route through `tsunami_tig_readb()`/`writeb()`; initialization enables the flash through `FLASH_ENABLE_PORT`, then probes `"cfi_probe"`, `"jedec_probe"`, and `"map_rom"` in sequence.
- Dependencies/integration/risk: tightly coupled to Alpha/Tsunami platform helpers and a maximum size cap `MAX_TIG_FLASH_SIZE`. Study note: the driver deliberately exposes only 8-bit operations and silently bounds copy loops by `MAX_TIG_FLASH_SIZE`; it never disables the flash again on exit.

## `sources/bpf-next/drivers/mtd/maps/uclinux.c`
- Purpose: generic uClinux memory-mapped ROM/RAM MTD exposing the filesystem image that follows the kernel BSS.
- Key symbols/config: `MAP_NAME` switches between `"rom"` and `"ram"` based on `CONFIG_MTD_ROM`; module param `physaddr` overrides the default start (`__bss_stop`); if size is unset it is parsed from a header word at `phys+8`; `_point` is overridden by `uclinux_point()` for direct mapping.
- Dependencies/integration/risk: depends on NOMMU/direct-mapped memory assumptions, `phys_to_virt()`, and `do_map_probe("map_rom"/"map_ram")`; it registers a single `"ROMfs"` partition. Risk is heavy architecture/layout dependence with minimal validation of the size/header format.

## `sources/bpf-next/drivers/mtd/maps/vmu-flash.c`
- Purpose: MTD frontend for Sega Dreamcast VMU memory cards over the Maple bus, exposing one MTD device per VMU partition.
- Key symbols/config: `memcard`, `vmupart`, `mdev_part`, and `vmu_cache` model partition metadata, bus state, and a one-block cache; `maple_vmu_read_block()` and `maple_vmu_write_block()` implement phased Maple transfers with wait queues/timeouts; `vmu_queryblocks()` recursively discovers partitions and registers `mtd_info` instances with custom `_read/_write/_sync`.
- Dependencies/integration/risk: integrates with Maple bus callbacks, async packet submission, hotplug, and MTD registration. Risk is high: busy-state handling is manual, timeout cleanup edits Maple queue internals directly, disconnect/failure paths appear leak-prone, and `vmu_flash_read_char()` returns errors through an `unsigned char`, which can truncate negative errno values.

## `sources/bpf-next/drivers/mtd/mtd_blkdevs.c`
- Purpose: common block-layer bridge for MTD “translation layers” (`mtd_blktrans_ops`), handling block device creation, blk-mq request dispatch, and MTD add/remove notification.
- Key symbols/config: `register_mtd_blktrans()` allocates a major and registers an MTD notifier; `add_mtd_blktrans_dev()` allocates a tag set/disk, chooses `devnum`, derives disk names, and exposes queue limits for discard/flush; `mtd_blktrans_work()` serializes requests under `dev->lock` and optionally runs translation-layer background work once per idle period.
- Dependencies/integration/risk: depends on `mtdcore`’s notifier and table mutex plus blk-mq/gendisk APIs. Study note: this layer assumes translation ops provide sector semantics (`blkshift`, `blksize`) and manages lifetime with both `kref` and MTD/module references, so teardown ordering is the main thing to understand.

## `sources/bpf-next/drivers/mtd/mtd_virt_concat.c`
- Purpose: device-tree-driven virtual concatenation layer that joins multiple partition MTDs into a synthetic concat MTD based on the `part-concat-next` property.
- Key symbols/config: `mtd_virt_concat_node` stores the referenced DT nodes and the backing `struct mtd_concat`; `mtd_virt_concat_node_create()` scans DT for concat chains; `mtd_virt_concat_add()` associates arriving partitions with pending concat items; `mtd_virt_concat_create_join()` creates/registers the virtual device with a generated `name1-name2-...-concat` name.
- Dependencies/integration/risk: tightly integrated with `mtdcore`, `mtdpart`, OF APIs, and `mtd_concat_create()`. Risks are lifecycle complexity and partial-failure recovery: destroy paths re-add child MTDs and manually touch partition lists, so this code is worth reading together with `mtdcore.c` and `mtdpart.c`.

## `sources/bpf-next/drivers/mtd/mtdblock.c`
- Purpose: writable block-emulation layer for generic MTDs, implementing 512-byte sectors on top of eraseblock-oriented flash.
- Key symbols/config: `mtdblk_dev` adds an eraseblock cache (`cache_data`, `cache_offset`, `cache_state`) over `mtd_blktrans_dev`; `do_cached_write()` performs read-modify-write by erase sector; `write_cached_data()` flushes dirty cache with `erase_write()`.
- Dependencies/integration/risk: plugs into `module_mtd_blktrans(mtdblock_tr)` and relies on `mtd_blkdevs.c` for block-device plumbing. Study note: the entire design is a compromise for NOR-like media; on NAND it warns users toward UBI block devices, and cache invalidation intentionally drops back to `STATE_EMPTY` after flush to avoid coherence assumptions.

## `sources/bpf-next/drivers/mtd/mtdblock_ro.c`
- Purpose: minimal block-emulation layer with direct 512-byte `mtd_read()`/`mtd_write()` sector access and no eraseblock cache.
- Key symbols/config: `mtdblock_add_mtd()` allocates a plain `mtd_blktrans_dev`, sets `devnum` from `mtd->index`, forces `readonly = 1`, and registers through `add_mtd_blktrans_dev()`.
- Dependencies/integration/risk: uses the same blktrans framework as `mtdblock.c` but strips functionality down to simple per-sector callbacks. Study note: the header says “writable only for RAM”, but the visible code unconditionally marks the disk read-only, so the comment and behavior are not obviously aligned.

## `sources/bpf-next/drivers/mtd/mtdchar.c`
- Purpose: the main `/dev/mtdX` character-device interface, including normal/raw data I/O, OOB I/O, OTP access, partition ioctls, and NOMMU mapping helpers.
- Key symbols/config: `mtd_file_info` tracks the target `mtd_info` plus mode (`NORMAL`, `RAW`, OTP modes); `mtdchar_read()`/`write()` use `mtd_kmalloc_up_to()` to stream large transfers safely; `mtdchar_ioctl()` implements the broad ioctl surface (`MEMERASE`, `MEMREAD`, OOB variants, `MTDFILEMODE`, OTP, `BLKPG`, ECC layout/stats).
- Dependencies/integration/risk: depends deeply on `mtdcore` locking (`master.chrdev_lock`), OOB layout helpers, compat ioctls, and partition APIs. Risk is mostly interface complexity: many legacy ioctls are preserved, error semantics around ECC/raw/OOB are nuanced, and write permission checks are split between open mode and per-ioctl policy.

## `sources/bpf-next/drivers/mtd/mtdconcat.c`
- Purpose: generic concatenation layer that turns multiple compatible MTDs into one larger virtual MTD with pass-through operations.
- Key symbols/config: `mtd_concat_create()` validates type/flags/OOB compatibility, sums sizes, picks callbacks from subdevice masters, and synthesizes erase-region metadata; read/write/OOB/erase/lock/badblock ops split a request across subdevices by translated offsets.
- Dependencies/integration/risk: consumed both by board map drivers and `mtd_virt_concat.c`; depends on generic MTD APIs only and leaves final device registration to the caller. Study note: erase-region construction is the trickiest part because it must merge uniform and variable erase layouts without losing alignment information.

## `sources/bpf-next/drivers/mtd/mtdcore.c`
- Purpose: central MTD core for device registration, lifetime/refcounting, sysfs/debugfs/proc exposure, nvmem integration, notifier delivery, and almost all generic MTD wrapper APIs.
- Key symbols/config: `add_mtd_device()`/`del_mtd_device()` manage the global `idr` and `mtd_class`; `mtd_device_parse_register()` is the main convenience path for defaults, OTP nvmem, partition parsing, optional virtual concat, and reboot notifier hookup; wrapper APIs implement erase/read/write/OOB/OTP/lock/badblock operations, including SLC-on-MLC emulation and ECC-stat propagation.
- Dependencies/integration/risk: this file is the hub for `mtdchar`, blktrans, partitions, nvmem, OF, debugfs, and reboot handling. Study note: understanding `mtd_get_master()`, partition offset translation, and reference/lifetime rules here is essential before changing any higher-level MTD frontend.

## `sources/bpf-next/drivers/mtd/mtdcore.h`
- Purpose: small internal header exposing just enough `mtdcore` internals for `mtd_blkdevs.c`, `mtdchar.c`, and partition code.
- Key symbols/config: exports `mtd_table_mutex`, `mtd_bdi`, `__mtd_next_device()`, partition add/delete helpers, parser entry points, char-device init/cleanup, and the `mtd_for_each_device()` iterator macro.
- Dependencies/integration/risk: not a general public API; it formalizes a narrow internal contract between core-adjacent source files. Study note: if a file only needs standard MTD APIs, it should not include this header.

## `sources/bpf-next/drivers/mtd/mtdoops.c`
- Purpose: persistent oops/panic logger that writes kernel log snapshots into an MTD partition as fixed-size records.
- Key symbols/config: module params `record_size`, `mtddev`, `dump_oops`; `mtdoops_hdr` prefixes each record with sequence, magic, and timestamp; `find_next_position()` scans existing records; `mtdoops_write()` uses `mtd_panic_write()` for panic paths and scheduled work for non-panic dumps.
- Dependencies/integration/risk: uses the kmsg dump API, MTD notifiers, erase/write primitives, and bad-block handling. Risks include tight assumptions (`record_size` multiple of 4096, device under 8 MiB, at least two eraseblocks) and the fact that panic-path persistence depends on the underlying driver implementing `_panic_write`.

## `sources/bpf-next/drivers/mtd/mtdpart.c`
- Purpose: MTD partitioning layer, including static partition creation, recursive subpartition support, parser registration/dispatch, and DT partition discovery.
- Key symbols/config: `allocate_partition()` handles `MTDPART_OFS_APPEND/NXTBLK/RETAIN` and `MTDPART_SIZ_FULL`, computes child geometry/flags, and may force read-only on alignment violations; `add_mtd_partitions()` registers children and optionally feeds them into virtual-concat discovery; parser support revolves around `struct mtd_part_parser`, `parse_mtd_partitions()`, and OF/fixed-partitions fallback.
- Dependencies/integration/risk: tightly coupled to `mtdcore`, OF, parser modules, and optional virtual concat. Study note: this file is where user-visible partition naming/order is fixed, and where many “partition extends past end / not erase-aligned / disabled but still registered for ordering” behaviors originate.
