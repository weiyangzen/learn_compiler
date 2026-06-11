## `sources/bpf-next/include/linux/mtd/doc2000.h`
- Purpose: register map and core private state for DiskOnChip 2000/Millennium/Millenium Plus NAND-like devices.
- Key symbols: large `DoC_*` register offset set, per-arch `ReadDOC_()`/`WriteDOC_()` accessors with different bus widths and `DOC_IOREMAP_LEN`, control/ECC mode bits, `struct Nand`, `struct DiskOnChip`, `doc_decode_ecc()`.
- Dependencies/integration: builds on `mtd_info` and `mutex`; this header is the hardware contract for DoC drivers. Risk/study notes: address constants and access width are architecture-sensitive, reserved ECC bits matter (`DOC_ECC_EN` includes `DOC_ECC_RESV`), and the private structs track current floor/chip selection state that higher-level driver logic must serialize with `lock`.

## `sources/bpf-next/include/linux/mtd/flashchip.h`
- Purpose: common flash-chip state model used by map/NOR/OneNAND style drivers.
- Key symbols: `flstate_t` unified chip state enum, `struct flchip` timing/state/waitqueue/mutex fields, `struct flchip_shared` for coordinating erase/write contention across partitions or interleaved chips.
- Dependencies/integration: depends on scheduler/waitqueue/mutex types; used as the per-chip concurrency and timing container beneath MTD map drivers. Risk/study notes: comments explicitly allow one `flchip` to represent multiple interleaved chips or partitions, so callers must not assume one-to-one physical mapping.

## `sources/bpf-next/include/linux/mtd/ftl.h`
- Purpose: on-media layout definitions for the Flash Translation Layer format.
- Key symbols: packed-ish logical metadata struct `erase_unit_header_t`, flag bits (`HIDDEN_AREA`, `REVERSE_POLARITY`, `DOUBLE_BAI`), and block allocation macros like `BLOCK_FREE()`, `BLOCK_ADDRESS()`, `BLOCK_TYPE()`.
- Dependencies/integration: mostly self-contained format definitions; consumers parse raw flash metadata with these fixed field sizes/macros. Risk/study notes: binary layout is ABI-like, so field widths/order are critical; no explicit `__packed` here means consumers implicitly rely on matching compiler/kernel ABI assumptions.

## `sources/bpf-next/include/linux/mtd/gen_probe.h`
- Purpose: generic chip-probing interface for map-based flash detection.
- Key symbols: `struct chip_probe` with `probe_chip()` callback, `mtd_do_chip_probe()` entry point.
- Dependencies/integration: ties together `flashchip.h`, `map.h`, and CFI metadata; probe implementations fill chip maps and CFI private state before an MTD device is instantiated. Risk/study notes: callback signature exposes low-level base offsets and chip maps directly, so probe code must align with map bus-width semantics.

## `sources/bpf-next/include/linux/mtd/hyperbus.h`
- Purpose: abstraction for HyperBus memory devices and controllers.
- Key symbols: command-bit macros (`HYPERBUS_RW`, `HYPERBUS_AS`, `HYPERBUS_BT`), `enum hyperbus_memtype`, `struct hyperbus_device`, `struct hyperbus_ops`, `struct hyperbus_ctlr`, register/unregister APIs.
- Dependencies/integration: wraps a `map_info` plus device-tree/controller linkage and exposes controller-specific burst read/write/copy/calibration hooks. Risk/study notes: controller ops own non-default address-space access and calibration; `hyperbus_register_device()` expects `np` and `ctlr` to be pre-populated, so probe order matters.

## `sources/bpf-next/include/linux/mtd/inftl.h`
- Purpose: kernel-side structures and helpers for Inverse NAND FTL block translation.
- Key symbols: `struct INFTLrecord` embeds `mtd_blktrans_dev`, media geometry, mapping tables (`PUtable`, `VUtable`), erase tracking, and OOB helpers `inftl_read_oob()`/`inftl_write_oob()`.
- Dependencies/integration: depends on `blktrans`, `mtd`, `nftl`, and userspace-visible `inftl-user.h`; used by block-translation drivers layered over raw flash. Risk/study notes: mapping tables and geometry fields are runtime-critical, and this is kernel-only (`#error` outside `__KERNEL__`).

## `sources/bpf-next/include/linux/mtd/jedec.h`
- Purpose: JEDEC parameter-page definitions for NAND devices.
- Key symbols: packed `struct jedec_ecc_info`, packed `struct nand_jedec_params`, feature bits like `JEDEC_FEATURE_16_BIT_BUS`, optional command bitmap `JEDEC_OPT_CMD_READ_CACHE`.
- Dependencies/integration: consumed by raw NAND identification code alongside ONFI parsing. Risk/study notes: structures are explicitly `__packed` and little-endian typed, so parsing must respect wire layout exactly.

## `sources/bpf-next/include/linux/mtd/lpc32xx_mlc.h`
- Purpose: minimal platform-data contract for LPC32xx MLC NAND controller.
- Key symbols: `struct lpc32xx_mlc_platform_data { dma_filter_fn dma_filter; }`.
- Dependencies/integration: probe code can use the DMA-engine filter to request the correct channel. Risk/study notes: this is pure board/platform glue; everything depends on the DMA filter callback being compatible with the controller driver’s expectations.

## `sources/bpf-next/include/linux/mtd/lpc32xx_slc.h`
- Purpose: same as the MLC header, but for the LPC32xx SLC NAND controller.
- Key symbols: `struct lpc32xx_slc_platform_data` with a `dma_filter_fn`.
- Dependencies/integration: board files/DT glue pass DMA selection logic into the SLC controller driver. Risk/study notes: nearly identical to the MLC variant, so mismatching the two platform data types would be an easy integration mistake.

## `sources/bpf-next/include/linux/mtd/map.h`
- Purpose: core abstraction for memory-mapped flash buses, especially NOR/map drivers.
- Key symbols: config-driven bank-width macros, `map_word` union, `struct map_info`, `struct mtd_chip_driver`, probe/destroy APIs, `inline_map_*()` accessors, `map_word_*()` helpers.
- Dependencies/integration: sits between board mapping drivers and chip drivers; chip probes operate through `map_read/map_write/map_copy_*` instead of raw MMIO. Risk/study notes: compile-time `CONFIG_MTD_MAP_BANK_WIDTH_*` changes ABI/behavior heavily, large bank widths fall back to memcpy-based indirect handling, and `simple_map_init()` only validates widths when complex mappings are disabled.

## `sources/bpf-next/include/linux/mtd/mtd.h`
- Purpose: central MTD API and object model shared by all memory-technology devices.
- Key symbols: `struct mtd_info` with geometry, OOB, pairing, operation callbacks, device/partition/master state; helper structs for erase/OOB/pairing; public wrappers like `mtd_read()`, `mtd_write()`, `mtd_erase()`, partition registration APIs, and many inline helpers.
- Dependencies/integration: everything in this subsystem hangs off `mtd_info`; device drivers fill low-level hooks, while users and filesystems consume the wrapper APIs. Risk/study notes: many helpers redirect to the master device for partitions, so offset translation via `mtd_get_master_ofs()` is a major semantic rule; OOB/pairing/layout hooks are optional but shape higher-level behavior.

## `sources/bpf-next/include/linux/mtd/mtdram.h`
- Purpose: init helper interface for RAM-backed fake MTD devices.
- Key symbols: `mtdram_init_device(struct mtd_info *mtd, void *mapped_address, unsigned long size, const char *name)`.
- Dependencies/integration: uses the generic `mtd_info` object to expose memory as an MTD device. Risk/study notes: very small surface area; lifetime/ownership of `mapped_address` is external to this header.

## `sources/bpf-next/include/linux/mtd/nand-ecc-mtk.h`
- Purpose: API for the Mediatek ECC engine used by NAND controllers.
- Key symbols: `enum mtk_ecc_mode`, `enum mtk_ecc_operation`, `struct mtk_ecc_stats`, `struct mtk_ecc_config`, encode/enable/wait/stats APIs, DT acquisition via `of_mtk_ecc_get()`.
- Dependencies/integration: host NAND controllers call into this standalone ECC engine for DMA/NFI-based encode/decode. Risk/study notes: config includes DMA address, strength, sectors, and length, so caller-side setup must match controller DMA layout exactly.

## `sources/bpf-next/include/linux/mtd/nand-ecc-mxic.h`
- Purpose: optional interface for Macronix external pipelined ECC engine support.
- Key symbols: getters for engine/ops, `mxic_ecc_process_data_pipelined()`, and stubs returning `NULL`/`-EOPNOTSUPP` when config symbols are absent.
- Dependencies/integration: bridges SPI/platform devices to the generic `nand_ecc_engine` abstraction. Risk/study notes: callers must handle compile-time-disabled stubs cleanly; this header intentionally makes feature presence a runtime-checkable contract.

## `sources/bpf-next/include/linux/mtd/nand-ecc-sw-bch.h`
- Purpose: software BCH ECC engine interface for NAND.
- Key symbols: `struct nand_ecc_sw_bch_conf` with tweak context, BCH control, buffers, error locations, erased-page `eccmask`; init/calculate/correct/cleanup/get_engine APIs plus `-ENOTSUPP` stubs.
- Dependencies/integration: plugs into the generic `nand_ecc_engine` framework and reuses `struct nand_device` plus lib BCH. Risk/study notes: request tweaking/bounce-buffer handling is part of the engine’s private state, so IO path correctness depends on proper init/cleanup pairing.

## `sources/bpf-next/include/linux/mtd/nand-ecc-sw-hamming.h`
- Purpose: software Hamming ECC engine interface for NAND.
- Key symbols: `struct nand_ecc_sw_hamming_conf`, public helpers for direct calculate/correct and engine-scoped variants, `sm_order` support for SmartMedia byte ordering, `-ENOTSUPP` stubs.
- Dependencies/integration: same engine framework as BCH but simpler ECC math. Risk/study notes: SmartMedia ordering is an explicit compatibility knob; callers must not mix raw/direct Hamming helpers with a mismatched layout assumption.

## `sources/bpf-next/include/linux/mtd/nand-gpio.h`
- Purpose: platform data for GPIO-driven NAND controllers.
- Key symbols: `struct gpio_nand_platdata` with partition list, `options`, `chip_delay`, and `adjust_parts()` callback.
- Dependencies/integration: board code can alter partition layout after size detection. Risk/study notes: `adjust_parts()` mutates platform partitioning based on probed size, so consumers need to treat partition arrays as dynamic board policy rather than static description.

## `sources/bpf-next/include/linux/mtd/nand-qpic-common.h`
- Purpose: shared register definitions, DMA transaction structures, and helper prototypes for Qualcomm QPIC/EBI2 NAND controllers.
- Key symbols: extensive register offsets/bitfields, controller limits (`NANDC_STEP_SIZE`, `MAX_NUM_STEPS`), DMA/BAM flags, `struct bam_transaction`, `struct desc_info`, `struct nandc_regs`, `struct qcom_nand_controller`, `struct qcom_nandc_props`, DMA prep/submission APIs.
- Dependencies/integration: low-level controller drivers use this as their hardware/DMA contract. Risk/study notes: register images are stored as contiguous little-endian DMA-able structs, many helpers depend on BAM vs ADM mode, and codeword/step terminology is hardware-defined here.

## `sources/bpf-next/include/linux/mtd/nand.h`
- Purpose: generic modern NAND device abstraction above raw/SPI-specific implementations.
- Key symbols: memory organization (`struct nand_memory_organization`), positions/iterators, ECC engine abstractions and helpers, `struct nand_device`, BBT APIs, register/unregister wrappers, many geometry conversion inlines.
- Dependencies/integration: this is the mid-layer between `mtd_info` and specialized NAND backends; it centralizes ECC selection, bad-block accounting, and request iteration. Risk/study notes: many helpers derive geometry from `memorg`, so device init must populate it correctly before `nanddev_init()`; page/block iterator helpers are important for understanding how upper MTD requests get split.

## `sources/bpf-next/include/linux/mtd/ndfc.h`
- Purpose: register definitions and small config structs for the NDFC NAND controller.
- Key symbols: `NDFC_*` offsets and control bits, `NDFC_MAX_BANKS`, `struct ndfc_controller_settings`, `struct ndfc_chip_settings`.
- Dependencies/integration: provides board/controller drivers with the MMIO programming model. Risk/study notes: bitfields like `NDFC_CCR_ARAC*` encode address-cycle/page-size mode coupling, so wrong mode selection will corrupt addressing.

## `sources/bpf-next/include/linux/mtd/nftl.h`
- Purpose: kernel-side structures and helpers for NAND Flash Translation Layer.
- Key symbols: block sentinel values (`BLOCK_NIL`, `BLOCK_FREE`, etc.), `struct NFTLrecord` with mapping tables and erase bookkeeping, mount/format/OOB helper prototypes, major/minor constants.
- Dependencies/integration: block-translation layer over MTD using `mtd_blktrans_dev`; also imports userspace-visible `nftl-user.h`. Risk/study notes: comments show some legacy baggage (`lastEUN should be suppressed`), suggesting old semantics preserved for compatibility.

## `sources/bpf-next/include/linux/mtd/onenand.h`
- Purpose: primary private interface for OneNAND devices.
- Key symbols: scan/release APIs, `struct onenand_chip` with hardware hooks, state, buffers, options, IRQ/completion/locking, helper macros for BufferRAM, Flex-OneNAND, options, and manufacturer IDs; platform data struct at end.
- Dependencies/integration: combines `flashchip` state machine with OneNAND register-level operations from `onenand_regs.h` and BBM support. Risk/study notes: many operations are replaceable board hooks, meaning behavior is highly platform-specific; comments document semantic ownership of fields and are worth following closely.

## `sources/bpf-next/include/linux/mtd/onenand_regs.h`
- Purpose: OneNAND register map, command values, and bitfield constants.
- Key symbols: translated register addresses through `ONENAND_MEMORY_MAP()`, command opcodes, SYS_CFG/CTRL/INT/ECC status bits, device-id interpretation bits, OTP offsets.
- Dependencies/integration: consumed directly by OneNAND controller/chip code. Risk/study notes: all addresses are word-address translated (`<< 1`), an easy source of mistakes if compared against datasheets using raw word indices.

## `sources/bpf-next/include/linux/mtd/onfi.h`
- Purpose: ONFI parameter-page and timing definitions for NAND.
- Key symbols: ONFI version/feature bits, timing-mode flags, packed `struct nand_onfi_params`, packed extended-param structs, reusable `struct onfi_params`.
- Dependencies/integration: raw NAND identification parses these structures and maps them into higher-level timing/config choices. Risk/study notes: little-endian packed wire-layout structs are ABI-critical; extended parameter pages are variable length, so consumers must use the length field rather than sizeof tricks.

## `sources/bpf-next/include/linux/mtd/partitions.h`
- Purpose: MTD partitioning API and parser registration interface.
- Key symbols: `struct mtd_partition`, special offset/size sentinels (`MTDPART_OFS_*`, `MTDPART_SIZ_FULL`), parser data/container structs, parser registration macros, add/del partition APIs.
- Dependencies/integration: used by masters and parsers to create static or discovered sub-partitions. Risk/study notes: writable partitions must be eraseblock-aligned per the comment; parser cleanup ownership is explicit via `cleanup()`.

## `sources/bpf-next/include/linux/mtd/pfow.h`
- Purpose: PFOW (Primary Function Overlay Window) register definitions and helper for LPDDR flash command submission.
- Key symbols: PFOW register offsets, LPDDR command codes/status bits, `send_pfow_command()` helper that writes command/address/count/data then triggers execution.
- Dependencies/integration: relies on `map_info`, `map_write()`, and `CMD()` from `qinfo.h`/map abstractions. Risk/study notes: command helper splits address/length across lower/upper words based on `map_bankwidth(map)`, so bus width directly affects register programming.

## `sources/bpf-next/include/linux/mtd/physmap.h`
- Purpose: platform-data contract for the generic `physmap` mapping driver.
- Key symbols: `struct physmap_flash_data` with bus width, init/exit/VPP callbacks, partition lists, PFOW base, and probe type strings.
- Dependencies/integration: board files hand this to `drivers/mtd/maps/physmap.c` to bind mapped flash to map/chip drivers. Risk/study notes: `probe_type` and `part_probe_types` decide downstream detection/parsing behavior, so this is a policy-heavy bridge rather than just static geometry.

## `sources/bpf-next/include/linux/mtd/pismo.h`
- Purpose: small platform-data definition for PISMO memory hardware.
- Key symbols: `struct pismo_pdata` with `set_vpp` callback, opaque `vpp_data`, and up to five chip-select physical addresses.
- Dependencies/integration: likely consumed by a PISMO map driver to expose multiple flash windows. Risk/study notes: very thin board contract; `cs_addrs` layout is the only visible hardware topology here.

## `sources/bpf-next/include/linux/mtd/plat-ram.h`
- Purpose: platform-data definition for generic RAM-backed MTD map devices.
- Key symbols: RO/RW constants, `struct platdata_mtd_ram` with map/probe strings, partitions, bank width, and `set_rw()` callback.
- Dependencies/integration: board/platform RAM-map drivers use it to expose RAM or ROM-like windows through MTD. Risk/study notes: `set_rw()` implies runtime toggling of writeability outside MTD core knowledge, so correctness depends on driver discipline.

## `sources/bpf-next/include/linux/mtd/platnand.h`
- Purpose: platform NAND board-data definitions for older/raw NAND controller integrations.
- Key symbols: `struct platform_nand_chip`, `struct platform_nand_ctrl`, `struct platform_nand_data`.
- Dependencies/integration: bridges platform-specific probe/control/data-path callbacks into `rawnand` drivers, including partitions and BBT options. Risk/study notes: this is legacy-style glue around `nand_chip` callbacks; the split between chip-level and controller-level settings is important when reading older drivers.

## `sources/bpf-next/include/linux/mtd/qinfo.h`
- Purpose: LPDDR/QINFO support types used by map-based LPDDR flash command sets.
- Key symbols: `struct lpddr_private`, `struct qinfo_query_info`, `struct qinfo_chip`, manufacturer/device fixup IDs, `lpddr_build_cmd()`, `CMD()`/`CMDVAL()` macros, `lpddr_cmdset()`.
- Dependencies/integration: builds on `map.h`, `flashchip.h`, `mtd.h`, and partition support; pairs with `pfow.h` for LPDDR command submission. Risk/study notes: `lpddr_private` uses a flexible counted array of `flchip`, so allocation size and `numchips` must stay consistent.

## `sources/bpf-next/include/linux/mtd/rawnand.h`
- Purpose: main raw NAND chip/controller API, mixing modern operation parser support with legacy interfaces.
- Key symbols: command/status constants, option bits, `struct nand_parameters`, ECC capability descriptors, timing structs/configs, operation instruction/subop/parser machinery, `struct nand_controller`, legacy hooks, `struct nand_chip`, and the public raw NAND helper prototypes.
- Dependencies/integration: extends generic `nand.h` into raw bus protocols, ONFI/JEDEC parsing, bad-block management, controller attach/exec_op flows, and legacy command-based drivers. Risk/study notes: this header is transitional and explicitly marks `struct nand_legacy` as deprecated; reading a driver requires distinguishing new `exec_op`/parser-based paths from old `cmdfunc`/IO_ADDR paths.

## `sources/bpf-next/include/linux/mtd/sh_flctl.h`
- Purpose: hardware definitions and private state for the SuperH FLCTL NAND controller.
- Key symbols: register accessor macros, control bitfields, ECC result enum, `struct sh_flctl` with embedded `nand_chip`, DMA channels, sequencing state, and `struct sh_flctl_platform_data`.
- Dependencies/integration: raw NAND controller driver uses this to program FLCTL, manage DMA, and expose partitions. Risk/study notes: the private struct stores command-sequencing shadow state (`seqin_*`, `erase1_*`, address-count bits), indicating the driver builds multi-step operations manually.

## `sources/bpf-next/include/linux/mtd/sharpsl.h`
- Purpose: platform-data definition for SharpSL NAND devices.
- Key symbols: `struct sharpsl_nand_platform_data` with bad-block pattern override, ECC layout override, partitions, and parser list.
- Dependencies/integration: lets board code specialize raw NAND bad-block scanning and OOB layout. Risk/study notes: overriding both BBT pattern and ECC layout means board data can materially change flash interpretation.

## `sources/bpf-next/include/linux/mtd/spear_smi.h`
- Purpose: platform-data definitions for the SPEAr serial memory interface controller.
- Key symbols: `MAX_NUM_FLASH_CHIP`, `DEFINE_PARTS` helper macro, `struct spear_smi_flash_info`, `struct spear_smi_plat_data`.
- Dependencies/integration: controller probe gets flash geometry, partitions, fast-mode support, and optional DT nodes for up to four chips. Risk/study notes: this header mixes legacy platform data with OF node pointers, reflecting dual discovery paths.

## `sources/bpf-next/include/linux/mtd/spi-nor.h`
- Purpose: central SPI NOR protocol, capability, and controller abstraction.
- Key symbols: extensive opcode/status/register definitions, SPI protocol encoding macros and `enum spi_nor_protocol`, hardware capability masks, `struct spi_nor_controller_ops`, `enum spi_nor_cmd_ext`, and `struct spi_nor`.
- Dependencies/integration: SPI NOR core uses this to negotiate read/program protocols with controllers and expose the device as `mtd_info`. Risk/study notes: protocol/capability masks are priority-ordered, so controller capability bits directly influence chosen fast-paths; DTR opcode-extension semantics are explicit and vendor-sensitive.

## `sources/bpf-next/include/linux/mtd/spinand.h`
- Purpose: SPI NAND core interface, operation templates, manufacturer/chip descriptors, and device object.
- Key symbols: many `SPI_MEM_OP` template macros for SDR/ODTR variants, feature/status register bits, timing constants, manufacturer tables, `struct spinand_info`, `struct spinand_device`, OTP descriptors, op-variant helpers, and public page/register/OTP operations.
- Dependencies/integration: layers NAND semantics onto `spi-mem`; chip tables declare memory organization, ECC requirements, cache-read/write variants, optional vendor ops, OTP/read-retry behavior. Risk/study notes: the core chooses among operation variants based on controller capability, and ODTR vs SSDR mode changes opcode/address/data templates substantially.

## `sources/bpf-next/include/linux/mtd/super.h`
- Purpose: helpers for mounting filesystems directly on MTD devices.
- Key symbols: `get_tree_mtd()` and `kill_mtd_super()`.
- Dependencies/integration: only available in-kernel; bridges `fs_context`/superblock logic with MTD-backed filesystems. Risk/study notes: tiny surface, but important because it is the filesystem-facing entry point rather than a flash-driver interface.
