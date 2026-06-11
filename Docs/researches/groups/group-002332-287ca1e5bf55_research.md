## `sources/bpf-next/drivers/mtd/inftlcore.c`
- Core INFTL block-translation driver for DiskOnChip NAND devices. Key entry points are `inftl_add_mtd()`, `inftl_remove_dev()`, sector I/O helpers (`inftl_readblock()`, `inftl_writeblock()`), OOB helpers, free-block allocation (`INFTL_findfreeblock()`/`INFTL_makefreeblock()`), chain folding (`INFTL_foldchain()`), and `mtd_blktrans_ops inftl_tr`.
- Integration is through the MTD block translation layer and on-media metadata in OOB (`struct inftl_oob`, `struct inftl_bci`). Main risks visible here are heuristic/fake CHS geometry, no wear-leveling beyond “fold longest chain”, many write paths ignore lower-level write return codes, and recovery logic relies heavily on chain consistency plus `MAX_LOOPS` loop guards.

## `sources/bpf-next/drivers/mtd/inftlmount.c`
- Mount/recovery side of INFTL: `find_boot_record()` locates the BNAND media header, parses partition metadata, allocates `PUtable`/`VUtable`, and seeds block state; `INFTL_mount()` then performs a 3-pass scan/rebuild/format cycle; `INFTL_formatblock()` erases a unit and re-establishes the erase mark.
- Dependencies are `inftlcore.c` OOB helpers and the MTD erase/read/badblock API. Study the three passes carefully: pass 1 reconstructs chains, pass 2 fixes ANAC-based loop issues, pass 3 formats unexplored blocks; visible risks are expensive full-block verification after erase, silent quick-mount cleanup erase, and a likely bug in pass 2 where `format_chain(s, first_block)` uses `first_block` from an earlier loop rather than the current `logical_block` chain head.

## `sources/bpf-next/drivers/mtd/lpddr/Kconfig`
- Declares LPDDR-related MTD options: `MTD_LPDDR`, `MTD_QINFO_PROBE`, and `MTD_LPDDR2_NVM`. Important dependency edges are `MTD_QINFO_PROBE -> MTD_LPDDR` and `MTD_LPDDR2_NVM -> MTD && ARM`.
- Integration role is purely build-time selection of PFOW/QINFO-based LPDDR drivers and the LPDDR2-NVM platform driver. The ARM restriction for LPDDR2-NVM is explicit and tied to `writel_relaxed()` usage in the source.

## `sources/bpf-next/drivers/mtd/lpddr/Makefile`
- Build glue for the LPDDR subtree: `qinfo_probe.o` behind `CONFIG_MTD_QINFO_PROBE`, `lpddr_cmds.o` behind `CONFIG_MTD_LPDDR`, and `lpddr2_nvm.o` behind `CONFIG_MTD_LPDDR2_NVM`.
- Integration note: `qinfo_probe.o` is the chip probe driver that feeds the command-set implementation in `lpddr_cmds.o`, while `lpddr2_nvm.o` is a separate platform-style driver.

## `sources/bpf-next/drivers/mtd/lpddr/lpddr2_nvm.c`
- Platform MTD driver for LPDDR2-NVM PCM memories using an “overlay window” register block. Important symbols are the PFOW/OW register offsets, LPDDR2 command opcodes, `struct pcm_int_data`, `ow_enable()`/`ow_disable()`, `lpddr2_nvm_do_op()`, and the MTD ops table `lpddr2_nvm_mtd_info`.
- It depends on `map_info` I/O helpers, MTD core registration, and platform resources for memory plus controller registers. The biggest visible risks are internal width inconsistencies (`BUS_WIDTH` is `0x20` while runtime logic tests `0x0004` for x32/stacked behavior), `mtd->writesize = 1` makes the “single-word program” alignment branch effectively dead, and `lpddr2_nvm_remove()` calls `mtd_device_unregister(dev_get_drvdata(...))` even though probe never stores that drvdata explicitly.

## `sources/bpf-next/drivers/mtd/lpddr/lpddr_cmds.c`
- Generic LPDDR flash command-set implementation layered on PFOW/QINFO-discovered chips. Key pieces are `lpddr_cmdset()`, the shared-chip arbitration (`get_chip()`, `chip_ready()`, `put_chip()`), ready polling in `wait_for_ready()`, and MTD ops for read/write/erase/lock/point.
- It integrates with `qinfo_probe.c` via `struct lpddr_private`, `struct qinfo_chip`, and PFOW helpers/macros. Study notes: this file is mostly about chip-state coordination and suspend/resume arbitration across partitions; the main risk area is complex concurrency around `shared->writing`/`shared->erasing`, where mistakes would manifest as deadlocks or incorrect resume ordering.

## `sources/bpf-next/drivers/mtd/lpddr/qinfo_probe.c`
- PFOW/QINFO probe driver that reads the LPDDR query tables, populates `struct qinfo_chip`, builds `struct lpddr_private`, and hands off to `lpddr_cmdset()`. Important symbols are `qinfo_array`, `lpddr_info_query()`, `lpddr_chip_setup()`, `lpddr_probe_chip()`, and the registered `mtd_chip_driver lpddr_chipdrv`.
- It depends on `map_info`, PFOW register definitions, and the LPDDR command-set constructor. Risks/study notes: the probe path uses boolean success/failure instead of richer errno flow, leaks are possible on some failure paths after allocating `qinfo`, and the probe is limited to a single PFOW window assumption (`map->pfow_base + 0x1000 < map->size`).

## `sources/bpf-next/drivers/mtd/maps/Kconfig`
- Top-level Kconfig menu for MTD mapping drivers. Important configuration hubs are `MTD_COMPLEX_MAPPINGS`, `MTD_PHYSMAP` plus its OF/compat/platform variants, and many board-specific map drivers (`AMD76XROM`, `ICHXROM`, `PXA2XX`, `PCMCIA`, `PLATRAM`, `LANTIQ`, etc.).
- Integration role is to select the address-mapping layer that sits beneath flash chip drivers (`cfi_probe`, `jedec_probe`, `map_rom`, `qinfo_probe`, etc.). Study note: `MTD_PHYSMAP` explicitly depends on `MTD_LPDDR`, so the generic physmap path can front LPDDR devices too.

## `sources/bpf-next/drivers/mtd/maps/Makefile`
- Build manifest for mapping drivers. Notable composition is `physmap.o := physmap-core.o` with optional `physmap-versatile.o`, `physmap-gemini.o`, and `physmap-ixp4xx.o` helpers; `map_funcs.o` is only built when `CONFIG_MTD_COMPLEX_MAPPINGS=y`.
- Integration note: the file shows the layering pattern clearly: board/chipset map drivers expose a `map_info`, then generic chip probes bind on top.

## `sources/bpf-next/drivers/mtd/maps/amd76xrom.c`
- Southbridge BIOS ROM-window map driver for AMD76x/AMD8111. Core structures are `amd76xrom_window`, `amd76xrom_map_info`, the ROM scanning loop in `amd76xrom_init_one()`, and cleanup in `amd76xrom_cleanup()`.
- It depends on PCI config-space register twiddling, `request_resource()`, `ioremap()`, and generic `do_map_probe("cfi_probe"/"jedec_probe")`. Study notes: it enables BIOS writes through config byte `0x40`, sizes the window from config byte `0x43`, and scans every 64 KiB; risk profile is old non-hotplug init logic plus chipset-specific assumptions about ROM window layout.

## `sources/bpf-next/drivers/mtd/maps/cfi_flagadm.c`
- Very simple fixed-map driver for the FlagaDM module. It hardcodes a 4 MiB CFI flash at `0x40000000` and registers four fixed partitions (`Bootloader`, `Kernel image`, `Initial ramdisk image`, `Persistent storage`).
- Dependencies are minimal: `ioremap()`, `simple_map_init()`, `do_map_probe("cfi_probe")`, and `mtd_device_register()`. Risk/study note: everything is board-constant and there is no resource reservation or dynamic probing fallback beyond CFI.

## `sources/bpf-next/drivers/mtd/maps/ck804xrom.c`
- Nvidia CK804/MCP55 BIOS ROM-window map driver. Important symbols are `DEV_CK804`/`DEV_MCP55`, the per-chipset config-space sizing logic, and the same 64 KiB scanning/probe loop pattern used in the other ROM-window drivers.
- It depends on PCI config registers `0x88/0x8c/0x90` for window sizing and `0x6d` for write-enable, then generic CFI/JEDEC probing. Visible risks are the highly chipset-specific window assumptions, disabled normal PCI driver registration (`#if 0`), and single-window global state.

## `sources/bpf-next/drivers/mtd/maps/dc21285.c`
- Custom map driver for flash behind the DEC DC21285/StrongARM companion chip, with special write-path handling and optional NetWinder CPLD gating. Important pieces are the custom `read/write/copy_to` hooks, bankwidth detection from `CSR_SA110_CNTL`, and board-specific probe choice (`cfi_probe` on EBSA285, `jedec_probe` otherwise).
- Integration is through a hand-built `map_info` rather than `simple_map_init()`. A visible correctness risk is `dc21285_copy_to_8()`, which only writes a single byte and does not loop over `len`, unlike the 16-bit and 32-bit variants.

## `sources/bpf-next/drivers/mtd/maps/esb2rom.c`
- Intel ESB/ESB2 firmware-hub ROM-window map driver. Key configuration symbols are `BIOS_CNTL`, `FWH_DEC_EN1`, and the `FWH_*` window masks used to compute how much of the top address space is decoded.
- It depends on PCI register control, a 4 MiB downward bias to expose FWH lock registers, and generic probe types. Study notes: it refuses to enable write access if BIOS lock policy blocks it; like the other legacy southbridge drivers, it uses single-instance global state and a manual first-match init path instead of full PCI driver registration.

## `sources/bpf-next/drivers/mtd/maps/ichxrom.c`
- Intel ICHx firmware-hub ROM-window driver with the same overall pattern as `esb2rom.c` but older register layout (`BIOS_CNTL`, `FWH_DEC_EN1`, `FWH_DEC_EN2`). The main logic computes decoded top-of-memory coverage, subtracts 4 MiB to reach lock registers, ioremaps the window, and probes at 64 KiB boundaries.
- Dependencies are PCI config space plus CFI/JEDEC map probing. Study note: this file is a representative legacy “find one matching southbridge and scan” driver; risks are again single-window global state and fragile dependence on chipset decode bits.

## `sources/bpf-next/drivers/mtd/maps/impa7.c`
- Fixed mapping driver for two NOR flash banks on implementa A7 boards. It probes each bank with `jedec_probe`, uses fixed platform addresses/sizes, and registers a single “FileSystem” partition on each successful bank.
- Dependencies are plain `ioremap()` + `simple_map_init()`. Risk/study note: the driver handles partial success across banks, but early failures can leave previously discovered devices mapped until module exit, and there is no resource reservation.

## `sources/bpf-next/drivers/mtd/maps/l440gx.c`
- Intel 440GX BIOS flash map driver. Important pieces are the VPP helper `l440gx_set_vpp()`, the fixed 1 MiB window at `0xfff00000`, and PIIX4 power-management I/O configuration used to control write enable lines.
- It depends on two PCI devices (`82371AB_0` and `_3`), I/O port toggling, and JEDEC/ROM probing. The visible risk is lifecycle handling around `pci_dev_put()`: the code drops references and still uses `dev`/`pm_dev` afterward in several branches, which looks like use-after-put/double-put territory.

## `sources/bpf-next/drivers/mtd/maps/lantiq-flash.c`
- OF/platform driver for Lantiq SoC NOR flash with custom address-swizzling during CFI probe and unlock-address fixups afterward. Key pieces are `ltq_read16()`, `ltq_write16()`, `ltq_copy_from()/copy_to()`, `LTQ_NOR_PROBING` vs `LTQ_NOR_NORMAL`, and the post-probe `cfi->addr_unlock1/2 ^= 1`.
- It depends on SoC-global `ebu_lock`, OF-compatible `"lantiq,nor"`, and generic `cfi_probe`. There is a clear visible bug in probe ordering: `ltq_mtd->map->virt = ...` is executed before `ltq_mtd->map` is allocated, so the first dereference is against an uninitialized pointer.

## `sources/bpf-next/drivers/mtd/maps/map_funcs.c`
- Out-of-line implementations of `simple_map_init()` hooks when complex mappings are enabled. It just wraps `inline_map_read/write/copy_from/copy_to` in callable functions and installs them into `map_info`.
- Integration role is ABI/build support: drivers calling `simple_map_init()` get function pointers instead of relying solely on inlines. The only functional guard is `BUG_ON(!map_bankwidth_supported(map->bankwidth))`.

## `sources/bpf-next/drivers/mtd/maps/netsc520.c`
- Fixed map driver for the AMD NetSc520 demo board, with four virtual partitions over a single flash bank. It probes in order `cfi_probe`, `map_ram`, then `map_rom`.
- Dependencies are minimal, but there is a visible configuration inconsistency: comments and partition layout describe a 16 MiB flash, while `WINDOW_SIZE` is only `0x00100000` (1 MiB) and partition offsets extend to `0x00f80000`, so the map size and partition scheme do not match.

## `sources/bpf-next/drivers/mtd/maps/nettel.c`
- Complex SnapGear/SecureEdge map driver for AMD SC520 systems, dynamically remapping PAR registers to discover either a small AMD boot flash plus Intel main flash or Intel-only boot layouts. Key mechanisms are the SC520 `PAR` encoding macros, MMCR mapping, runtime reprobe of Intel windows, and a reboot notifier that forces Intel flash back to read mode.
- Dependencies are deep board/chipset knowledge (`CONFIG_MTD_CFI_INTELEXT`, SC520 PARs, cache flushes, CFI private commands). Study notes: this file is valuable for understanding pre-DT, pre-platform-driver map orchestration; risk is complexity rather than a single obvious local bug.

## `sources/bpf-next/drivers/mtd/maps/pci.c`
- Generic PCI-backed map driver with board-specific init/translate callbacks. Supported visible backends are Intel IQ80310 and Intel/DEC DC21285; `struct mtd_pci_info` supplies init/exit/address translation, and `mtd_pci_probe()` glues that into `do_map_probe()`.
- It depends on PCI BAR/ROM resources plus custom translation functions for odd board mappings. Risk/study note: the generic structure is clean, but `mtd_device_register()` is called without checking its return value, so registration failures would leak probed state.

## `sources/bpf-next/drivers/mtd/maps/pcmciamtd.c`
- PCMCIA flash/ROM/RAM map driver with two access modes: direct window access and remapped-window access for large cards. Important symbols are `struct pcmciamtd_dev`, `remap_window()`, CIS tuple parsers, module parameters (`bankwidth`, `force_size`, `setvpp`, `mem_type`, etc.), and the `pcmcia_driver` hooks.
- It depends on the PCMCIA core, `map_info`, and MTD chip probes (`jedec_probe`, `cfi_probe`, `map_ram`, `map_rom`). Study notes: this is a good example of mapping-layer virtualization over a banked aperture; visible risks are minimal but include swapped suspend/resume debug messages and very parameter-driven behavior that can override CIS-derived geometry.

## `sources/bpf-next/drivers/mtd/maps/physmap-core.c`
- Central generic “physmap” driver for memory-mapped flash/RAM/ROM. Key responsibilities are OF vs platform-data initialization (`physmap_flash_of_init()`/`physmap_flash_pdata_init()`), optional GPIO-extended addressing, optional per-platform map overrides, probing via `do_map_probe()`, multi-map concatenation, and partition parsing/registration.
- Dependencies are broad: platform resources, OF bindings, `physmap-*.c` helpers, runtime PM, `mtd_concat`, and optional addr GPIOs. Study notes: this is the main integration hub for map drivers; visible risk is that `map.size` is derived as a power-of-two window (`BIT(win_order + gpio_bits)`) rather than directly using `resource_size(res)`, which can overstate coverage when the resource size is not an exact power of two.

## `sources/bpf-next/drivers/mtd/maps/physmap-gemini.c`
- Gemini-specific physmap add-on that gates every map access through pinctrl state changes and validates flash wiring from a syscon global-status register. Important symbols are `GLOBAL_STATUS`, flash type/width masks, `struct gemini_flash`, and the wrapped map ops `gemini_flash_map_*()`.
- It depends on syscon/regmap, pinctrl states `"enabled"`/`"disabled"`, and the generic physmap core calling `of_flash_probe_gemini()`. A visible design risk is the use of a single static global `gf`, so multiple Gemini flash instances would share one mutable state object.

## `sources/bpf-next/drivers/mtd/maps/physmap-gemini.h`
- Small config wrapper exposing `of_flash_probe_gemini()` when `CONFIG_MTD_PHYSMAP_GEMINI` is enabled and a stub otherwise.
- Integration role is purely compile-time decoupling between `physmap-core.c` and the Gemini helper implementation.

## `sources/bpf-next/drivers/mtd/maps/physmap-ixp4xx.c`
- IXP4xx-specific physmap add-on for little-endian address/data swizzling on the expansion bus. Core logic is in `flash_read16()/flash_write16()`, `ixp4xx_read16()`, and the custom `ixp4xx_copy_from()` byte reconstruction path.
- It depends on the generic physmap core to supply the resource and to call `of_flash_probe_ixp4xx()` for `"intel,ixp4xx-flash"`. Study note: this file is specifically about command/data lane correction; it installs `read`/`write`/`copy_from` but intentionally leaves `copy_to` unset.

## `sources/bpf-next/drivers/mtd/maps/physmap-ixp4xx.h`
- Thin config wrapper for `of_flash_probe_ixp4xx()`, with a no-op stub when the feature is disabled.
- Integration is straightforward header-only plumbing for `physmap-core.c`.

## `sources/bpf-next/drivers/mtd/maps/physmap-versatile.c`
- Versatile/Integrator/RealView physmap add-on focused on flash write-protect and VPP control via syscon/EBI registers. Important pieces are the `versatile_flashprot` enum, syscon match table, `ap_flash_init()`, and the per-platform `*_set_vpp()` callbacks.
- It depends on OF syscon lookup, optional EBI register access, and generic physmap passing in a `map_info`. Study note: like the Gemini helper, it uses shared static state (`syscon_regmap`, `versatile_flashprot`) across instances.

## `sources/bpf-next/drivers/mtd/maps/physmap-versatile.h`
- Compile-time wrapper for `of_flash_probe_versatile()` with a stubbed no-op form when the config is disabled.
- Its only role is to let `physmap-core.c` call the hook unconditionally.

## `sources/bpf-next/drivers/mtd/maps/pismo.c`
- I2C EEPROM-based discovery driver for PISMO memory modules. It reads a packed EEPROM layout (`struct pismo_eeprom` / `struct pismo_cs_block`), decodes per-chip-select memory type/width/size, and spawns child platform devices such as `"physmap-flash"` and `"mtd-ram"`.
- Dependencies are I2C, platform devices, and the child drivers’ platform-data ABIs (`physmap_flash_data`, `platdata_mtd_ram`). A visible risk is that `pdata` is optional only for VPP hookup, but later `pismo_probe()` unconditionally uses `pdata->cs_addrs[i]`, so absent platform data would lead to a null dereference.

## `sources/bpf-next/drivers/mtd/maps/plat-ram.c`
- Generic platform-device RAM map driver. It builds a `map_info` from a memory resource plus `struct platdata_mtd_ram`, probes either the configured map types or `map_ram`, and registers the result with optional partition parsing.
- Dependencies are platform resources, `simple_map_init()`, and the `platdata_mtd_ram` callback/partition ABI. Visible risk: after `mtd_device_parse_register()`, the code additionally calls `mtd_device_register()` when `pdata->nr_partitions` is nonzero, which looks inverted relative to the comment and risks duplicate registration semantics.

## `sources/bpf-next/drivers/mtd/maps/pxa2xx-flash.c`
- Platform map driver for Intel XScale PXA2xx systems. Important pieces are cached and uncached mappings of the same flash resource, `pxa2xx_map_inval_cache()` for D-cache invalidation, and platform-data-driven probe type/partition info (`struct flash_platform_data`).
- It depends on platform resources, `map_info.cached`, and MTD partition parsing. Study note: the driver continues if `ioremap_cache()` fails, but `mtd_device_parse_register()` return is ignored, so partition/registration errors are not surfaced back to probe.
