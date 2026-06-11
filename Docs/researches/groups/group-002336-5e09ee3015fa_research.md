## `sources/bpf-next/drivers/mtd/nand/raw/atmel/nand-controller.c`
- Purpose: main Atmel/Microchip raw NAND controller driver, covering older SMC-based controllers and newer HSMC/NFC-based controllers, with DT probing, chip enumeration, timing setup, DMA/PIO transfers, and PMECC-backed page read/write paths.
- Important symbols: `struct atmel_nand_controller[_caps|_ops]` abstracts per-SoC behavior; `struct atmel_nand`/`struct atmel_nand_cs` model per-chip/per-CS state; `struct atmel_hsmc_nand_controller` adds NFC SRAM, IRQ/completion, and command state in `struct atmel_nfc_op`.
- Command/data path: SMC controllers execute generic `nand_operation` instructions directly (`atmel_smc_nand_exec_instr()`), while HSMC uses `nand_op_parser` patterns and packages command/address/data into NFC register transactions via `atmel_nfc_exec_op()`.
- ECC integration: `atmel_nand_pmecc_*` and `atmel_hsmc_nand_pmecc_*` wire PMECC into page I/O; `atmel_nand_pmecc_init()` chooses ECC strength/sector size from DT or NAND requirements, allocates a PMECC user, sets BCH mode, and assigns large-page OOB layout.
- Timing/configuration: `atmel_smc_nand_prepare_smcconf()` converts SDR NAND timings into SMC/HSMC cycle/setup/pulse fields, handles ONFI timing edge cases (`tADL`, `tRHZ`, `tREA`), and enables 16-bit mode / native R/B routing where applicable.
- Dependencies: Linux NAND core (`nand_scan`, op parser, OOB layout APIs), syscon/regmap for SMC/HSMC and EBI CSA, DMAEngine, GPIO descriptors, DT parsing, and `pmecc.h`.
- Integration role: platform driver `atmel-nand-controller` chooses capability tables from OF match data and legacy-DT heuristics, initializes clocks/syscon/DMA, then registers one or more MTD devices from child NAND nodes or old single-device bindings.
- Risks/study notes: legacy binding support mutates behavior based on DT properties and child compatibility; DMA falls back silently to CPU I/O on failures; HSMC optimized page reads require native R/B wiring; `at91sam9263-ebi1` path mutates `ebi_csa->offs` from matched static data, which is worth reviewing for shared-data safety assumptions.

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/pmecc.c`
- Purpose: standalone Atmel PMECC engine driver plus reusable ECC helper library for NAND controller users.
- Important symbols: `struct atmel_pmecc` owns registers/caps/lock; `struct atmel_pmecc_user` caches chosen configuration and allocates BCH scratch arrays; `struct atmel_pmecc_caps` describes SoC-specific strength tables, error-location register layout, and behavior flags.
- ECC algorithm split: hardware computes syndromes/remainders and error locations, while software builds Galois-field tables, computes full syndromes (`atmel_pmecc_substitute()`), derives sigma polynomials (`atmel_pmecc_get_sigma()`), and flips data/ECC bits in `atmel_pmecc_correct_sector()`.
- Configuration path: `atmel_pmecc_prepare_user_req()` validates requested page/OOB/ECC geometry and picks the strongest supported ECC that fits; `atmel_pmecc_create_user()` lays out all scratch buffers in one devm allocation and precomputes register cache values.
- Runtime API: exported helpers include `devm_atmel_pmecc_get()`, `atmel_pmecc_enable()/disable()`, `atmel_pmecc_wait_rdy()`, `atmel_pmecc_get_generated_eccbytes()`, and `atmel_pmecc_correct_erased_chunks()`.
- Dependencies: MMIO polling, platform resources, DT phandles/legacy fallbacks, NAND core enums, and the paired controller driver that feeds page/OOB data.
- Integration role: can be a separate DT-described ECC engine (`ecc-engine` phandle) or be instantiated from legacy NAND resources embedded in the consuming platform device.
- Risks/study notes: correctness depends on careful GF-table generation and sigma/error-location math; `atmel_pmecc_wait_rdy()` serializes engine use via a mutex begun in `enable()` and released in `disable()`, so callers must keep those paired; legacy fallback hardcodes resource indices.

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/pmecc.h`
- Purpose: public interface between Atmel NAND controller code and the PMECC engine implementation.
- Important symbols: `struct atmel_pmecc_user_req` captures requested page/OOB/ECC geometry; constants `ATMEL_PMECC_MAXIMIZE_ECC_STRENGTH`, `ATMEL_PMECC_SECTOR_SIZE_AUTO`, and `ATMEL_PMECC_OOBOFFSET_AUTO` signal auto-selection behavior.
- Exported API: acquisition (`devm_atmel_pmecc_get()`), per-chip session creation (`atmel_pmecc_create_user()`), engine lifecycle (`reset`, `enable`, `disable`, `wait_rdy`), and data-plane hooks for correction and ECC-byte extraction.
- Dependencies/integration: included by `nand-controller.c`; assumes Linux `struct device` and opaque `struct atmel_pmecc`/`struct atmel_pmecc_user` definitions from the C file.
- Risks/study notes: header exposes only opaque handles, so all geometry derivation happens in the C implementation; consumers must respect the enable/wait/disable protocol.

## `sources/bpf-next/drivers/mtd/nand/raw/au1550nd.c`
- Purpose: board-specific NAND glue for Au1550 static-memory NAND interface using direct MMIO and platform data.
- Important symbols: `struct au1550nd_ctx` bundles `nand_controller`, `nand_chip`, chip-select number, and mapped base; `find_nand_cs()` derives the active chip-select by reading static-memory decode registers.
- I/O path: implements byte/word buffer transfers with explicit `wmb()` draining after each access, a ready/busy poll on `AU1000_MEM_STSTAT`, and `exec_op` over generic `nand_operation` instructions.
- ECC/configuration: defaults `chip->ecc.engine_type` to `NAND_ECC_ENGINE_TYPE_SOFT`; `attach_chip` fills in Hamming if software ECC was selected without an explicit algorithm.
- Dependencies: platform data `struct au1550nd_platdata`, Au1x00 MMIO helpers/register definitions, raw NAND core, and MTD partition registration.
- Integration role: simple platform driver allocating one chip, scanning it, and registering MTD partitions from platform data.
- Risks/study notes: still uses manual `request_mem_region()`/`ioremap()` and raw `kfree`; `mtd_device_register()` return value is ignored; CE is toggled around the whole op without finer sequencing; ready polling is busy-ish and board-specific.

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/Makefile`
- Purpose: builds the legacy BCM47xx BCMA NAND driver as `bcm47xxnflash.o`.
- Important configuration: always links `main.o` and `ops_bcm4706.o`; module is enabled by `CONFIG_MTD_NAND_BCM47XXNFLASH`.
- Integration role: separates generic probe/registration (`main.o`) from BCM4706-specific controller operations.
- Study notes: no support for alternate chip variants in this Makefile; hardware specialization is handled in source.

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/bcm47xxnflash.h`
- Purpose: shared private header for the BCM47xx NAND driver.
- Important symbols: `struct bcm47xxnflash` stores the BCMA ChipCommon pointer, embedded `nand_chip`, current command/page/column state, and a small `id_data` cache for nonstandard READID handling.
- Dependencies: BCMA ChipCommon structures plus NAND/MTD core types.
- Integration role: consumed by `main.c` and `ops_bcm4706.c`; exposes `bcm47xxnflash_ops_bcm4706_init()`.
- Study notes: stateful fields (`curr_command`, `curr_page_addr`, `curr_column`) are central because this driver implements the legacy NAND callbacks rather than `exec_op`.

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/main.c`
- Purpose: BCMA-platform probe/remove wrapper for BCM47xx NAND.
- Important flow: allocates `struct bcm47xxnflash`, binds controller data to `nand_chip`, derives `bcma_drv_cc` from platform data, dispatches to BCM4706-specific init when chip ID matches, then registers partitions through `mtd_device_parse_register()`.
- Dependencies: BCMA platform data (`struct bcma_nflash`), the BCM4706 ops initializer, and the MTD partition parser `"bcm47xxpart"`.
- Integration role: very thin top-level driver; all real NAND semantics live in `ops_bcm4706.c`.
- Risks/study notes: only BCM4706 is supported; unsupported chips fail probe with `-ENOTSUPP`; teardown uses `nand_cleanup()` after unregister as expected.

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/ops_bcm4706.c`
- Purpose: BCM4706-specific NAND implementation on top of BCMA ChipCommon nonstandard control/data registers.
- Important symbols/configuration: `NCTL_*` bits encode command sequencing; `NFLASH_READY_RETRIES` bounds polling loops; `bcm47xxnflash_ops_bcm4706_ns_to_cycle()` derives wait-counter fields from clock frequency.
- I/O model: implements legacy NAND callbacks (`cmd_ctrl`, `cmdfunc`, `read_byte`, `read_buf`, `write_buf`, `dev_ready`) because BCM4706 command/address/page/column handling does not map cleanly to standard core helpers.
- Read/write path: `bcm47xxnflash_ops_bcm4706_read()` and `_write()` program row/column registers, issue READSTART/SEQIN-style controller commands, then transfer 32-bit words through `BCMA_CC_NFLASH_DATA`.
- Initialization: enables NAND access, computes wait counters from package option or PLL, calls `nand_scan()`, then derives and programs row/column size encoding for `BCMA_CC_NFLASH_CONF`.
- ECC: explicitly unimplemented, with `ecc.engine_type = NAND_ECC_ENGINE_TYPE_NONE`; BBT is stored in flash with `NAND_BBT_USE_FLASH`.
- Risks/study notes: code assumes 4-byte aligned transfer granularity in several places; many errors only log and return early without richer recovery; READID is fully cached because the hardware requires a special final cycle; this is a legacy callback-style driver rather than `exec_op`.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/Kconfig`
- Purpose: configuration menu for Broadcom BRCMNAND core and its SoC glue drivers.
- Important configuration: `MTD_NAND_BRCMNAND` is the main controller; optional glue drivers cover BCM63xx, BCMA, BCMBCA, BRCMSTB, and iProc variants with platform-specific defaults/dependencies.
- Integration role: core driver can be built independently, while glue modules register the controller on specific bus/SoC environments.
- Study notes: BCMA glue depends on both `BCMA_NFLASH` and `BCMA`; defaults tie several glue drivers to architecture symbols.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/Makefile`
- Purpose: build rules for the Broadcom BRCMNAND core and glue drivers.
- Important configuration: link order is explicitly documented as significant so more specific glue drivers precede generic ones; `brcmnand.o` is the core module behind `CONFIG_MTD_NAND_BRCMNAND`.
- Integration role: separates core controller logic from per-platform registration shims like `iproc_nand.o`, `bcmbca_nand.o`, `bcm6368_nand.o`, `brcmstb_nand.o`, and `bcma_nand.o`.
- Study notes: the comment indicates symbol/link-resolution sensitivity across glue drivers.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcm6368_nand.c`
- Purpose: BCM6368 SoC glue for the generic BRCMNAND core, mainly handling controller-ready interrupt register semantics.
- Important symbols: `struct bcm6368_nand_soc` extends `brcmnand_soc` with an interrupt MMIO base; `bcm6368_nand_intc_ack()` and `_set()` translate generic ctlrdy ack/enable into BCM6368 register operations.
- Dependencies: `brcmnand.h` core APIs, DT match `"brcm,nand-bcm6368"`, and named MMIO resource `"nand-int-base"`.
- Integration role: initializes SoC callbacks, disables/acks interrupts, then delegates to `brcmnand_probe()`.
- Risks/study notes: only controller-ready interrupt is handled; other status bits are intentionally ignored/masked.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcma_nand.c`
- Purpose: BCMA-bus glue for the generic BRCMNAND controller on supported Broadcom chips other than BCM4706.
- Important symbols: `struct brcmnand_bcma_soc` stores the BCMA ChipCommon pointer; `brcmnand_bcma_read_reg()`/`_write_reg()` map generic BRCMNAND offsets into BCMA registers and selectively byte-swap fields that are exposed big-endian.
- Data-path nuance: `brcmnand_bcma_prepare_data_bus()` resets `BCMA_CC_NAND_CACHE_ADDR` before accesses to keep the flash-cache window aligned.
- Dependencies: BCMA ChipCommon, `brcmnand_soc.ops`, and `brcmnand_probe()`.
- Integration role: provides non-MMIO `read_reg`/`write_reg` hooks so the core can operate against BCMA transport; rejects BCM4706 and instructs users to use `bcm47xxnflash`.
- Risks/study notes: register swapping is offset-specific and easy to regress if new offsets are added; this file is why the core has the `BRCMNAND_NON_MMIO_FC_ADDR` special case.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcmbca_nand.c`
- Purpose: BCMBCA platform glue for BRCMNAND with custom interrupt control and safer flash-cache reads.
- Important symbols: `bcmbca_nand_intc_ack()`/`_set()` manage controller-ready bits; `bcmbca_read_data_bus()` chooses `memcpy()` only when both source and destination satisfy architecture alignment requirements, otherwise falls back to `memcpy_fromio()`.
- Dependencies: named MMIO resource `"nand-int-base"`, DT match `"brcm,nand-bcm63138"`, and `brcmnand_probe()`.
- Integration role: injects SoC callbacks plus a specialized data-bus reader into the core.
- Risks/study notes: alignment logic exists specifically because ordinary `memcpy()` may issue incompatible accesses against the NAND cache window.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmnand.c`
- Purpose: main Broadcom BRCMNAND controller driver, supporting many hardware revisions, ECC/OOB layout setup, raw command execution, PIO and DMA/EDU page transfers, suspend/resume, and multi-chip-select registration.
- Important symbols: `struct brcmnand_controller` is the central state object for registers, revision-dependent layouts, IRQ/DMA/EDU resources, and host list; `struct brcmnand_host` models one NAND CS; `struct brcmnand_cfg` mirrors programmed geometry/ECC settings.
- Revision abstraction: large tables (`brcmnand_regs_v*`, `flash_dma_regs_v*`, CS offset arrays) plus `brcmnand_revision_init()` encode register layout, max sizes, features, ECC bitfields, and command-shift quirks per controller version.
- Command/data path: v5+ uses low-level `exec_op` by emitting LL op words (`brcmnand_low_level_op()`); older controllers translate a limited subset of NAND operations through `native_cmd_conv[]`. Read/write page paths use 512-byte flash-cache chunks, with optional FLASH_DMA or EDU acceleration.
- ECC/OOB handling: only on-host HW ECC is supported; `brcmnand_setup_dev()` derives ECC geometry from DT strap or NAND requirements, programs controller config, and `brcmstb_choose_ecc_layout()` installs Hamming/BCH OOB layouts. Raw page/oob operations temporarily disable controller ECC.
- SoC integration: generic `brcmnand_soc` hooks allow custom interrupt ack/enable, APB/cache preparation, direct data-bus reads, and non-MMIO register access; this is how BCMA, BCM6368, BCMBCA, and iProc reuse the core.
- Power/write-protect: module parameter `wp_on` controls how NAND_WP is managed around erase/program; suspend/resume caches per-CS config and transport-engine state, then restores and resets chips.
- Dependencies: NAND core, MTD partitioning, DT child CS nodes `"brcm,nandcs"`, DMA mapping, clocks, platform resources, and optional platform data fallback.
- Risks/study notes: file is highly revision-conditional and mixes legacy and modern NAND APIs; `disable_ctrl_irqs()` nulls `flash_dma_base` when falling back to poll mode, which permanently disables DMA for the session; erased-page verification is software-only for controller versions before 7.2; many paths depend on correct OOB sector sizing and ECC level encoding.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmnand.h`
- Purpose: shared core/glue header for Broadcom BRCMNAND.
- Important symbols: `struct brcmnand_soc` declares SoC callback hooks for interrupt control, data-bus preparation, flash-cache reads, and alternate register I/O; `struct brcmnand_io_ops` defines the non-MMIO register transport used by BCMA glue.
- Endianness helpers: `brcmnand_readl()`/`brcmnand_writel()` abstract MIPS big-endian vs normal relaxed I/O behavior; `BRCMNAND_NON_MMIO_FC_ADDR` is a sentinel offset for special flash-cache access paths.
- Integration role: provides the minimal interface needed by the core and all glue drivers, plus exported `brcmnand_probe()` / `brcmnand_remove()` and PM ops.
- Study notes: the static inline helpers make SoC hooks effectively optional; if `ops` is present, the core routes register accesses through it.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmstb_nand.c`
- Purpose: minimal STB-platform wrapper for the generic BRCMNAND controller.
- Important flow: OF match `"brcm,brcmnand"`; `probe()` just calls `brcmnand_probe(pdev, NULL)` and uses generic remove/PM hooks.
- Integration role: default glue when no SoC-specific transport/interrupt adaptation is needed.
- Study notes: all substantive behavior lives in `brcmnand.c`.

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/iproc_nand.c`
- Purpose: iProc-specific glue for BRCMNAND, mainly adapting interrupt signaling and APB endianness mode around FIFO/cache accesses.
- Important symbols: `struct iproc_nand_soc` adds IDM/ext MMIO bases and a spinlock; `iproc_nand_intc_ack()` and `_set()` translate generic ctlrdy handling; `iproc_nand_apb_access()` flips `IPROC_NAND_APB_LE_MODE` depending on CPU endianness and whether parameter-page or ordinary NAND data is being accessed.
- Dependencies: named resources `"iproc-idm"` and `"iproc-ext"`, DT match `"brcm,nand-iproc"`, and the generic BRCMNAND core.
- Integration role: supplies SoC callbacks to `brcmnand_probe()` so the shared core can use the correct interrupt and bus-access semantics.
- Risks/study notes: APB mode changes are lock-protected because both interrupt control and FIFO endian mode share the IDM register; parameter-page accesses deliberately differ from normal data accesses on big-endian systems.
