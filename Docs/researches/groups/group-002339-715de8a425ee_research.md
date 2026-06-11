## `sources/bpf-next/drivers/mtd/nand/raw/hisi504_nand.c`
- Purpose: platform driver for the Hisilicon 504 NAND controller, wiring MMIO/DMA/IRQ handling into the raw NAND core’s legacy hooks plus `attach_chip`.
- Important symbols: `struct hinfc_host` carries controller/chip state, DMA addresses, cached address cycles, and IRQ status; register macros describe controller, DMA, IRQ, and ECC registers. Command flow is split across `hisi_nfc_cmdfunc()`, `set_addr()`, and per-command helpers like `hisi_nfc_send_cmd_readstart()` / `...pageprog()` / `...erase()`.
- ECC/configuration: host-side ECC support is only partially implemented. `hisi_nfc_ecc_probe()` accepts `ecc.size == 1024` and strength `16/24/40/8`, but only strength 16 is actually configured further; OOB layout support is only defined for 2 KiB pages and only exposes free bytes (`.ecc` returns `-ENOTSUPP`).
- Dependencies/integration: depends on DT-compatible `hisilicon,504-nfc`, two MMIO resources, one IRQ, coherent DMA buffers, and the Linux raw NAND legacy interface (`cmdfunc`, `read_byte`, `read_buf`, `write_buf`). It registers an MTD device after `nand_scan()`.
- Risks: suspend logic looks suspicious because it returns success when controller status bit is 0 and DMA start bit is set, which reads like “busy” rather than “idle”; `hisi_nfc_attach_chip()` ignores the return value of `hisi_nfc_ecc_probe()`; ECC correction accounting is implemented only for strength 16; page-size support is effectively limited to 2 KiB.
- Study notes: this driver mixes legacy byte/buffer access with controller-side full-page DMA transfers and caches the last read address to avoid redundant `READSTART` operations.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/Kconfig`
- Purpose: Kconfig entry points for Ingenic NAND and ECC/BCH support.
- Important symbols: `MTD_NAND_JZ4780` enables the main Ingenic NAND controller driver; hidden `MTD_NAND_INGENIC_ECC` gates common ECC support; `MTD_NAND_JZ4740_ECC`, `MTD_NAND_JZ4725B_BCH`, and `MTD_NAND_JZ4780_BCH` build SoC-specific ECC engines.
- Dependencies: the main NAND driver requires `MIPS || COMPILE_TEST` and `JZ4780_NEMC`; ECC engine options are only visible inside `if MTD_NAND_JZ4780`.
- Integration role: selects whether the common NAND front-end can bind to a separate ECC engine exposed through DT.
- Risks: the menu structure ties all three ECC engine drivers to `MTD_NAND_JZ4780`, even though two are for older SoCs; that is a build/config coupling worth checking when studying enablement paths.
- Study notes: module names are documented here (`jz4740-ecc`, `jz4725b-bch`, `jz4780-bch`).

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/Makefile`
- Purpose: build wiring for the Ingenic NAND/ECC subtree.
- Important symbols: `ingenic_nand.o` is composed from `ingenic_nand_drv.o` and conditionally `ingenic_ecc.o`; SoC-specific ECC providers are separate modules/objects.
- Dependencies/integration: `CONFIG_MTD_NAND_INGENIC_ECC` controls whether the common ECC abstraction is linked into the main NAND driver; the standalone ECC engines are built independently from their own configs.
- Risks: none in logic, but this file shows the architecture clearly: one NAND front-end plus pluggable ECC backends.
- Study notes: useful for understanding symbol ownership before reading call paths in the C files.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_ecc.c`
- Purpose: common ECC-controller abstraction layer shared by Ingenic NAND front-end and SoC-specific ECC/BCH engines.
- Important symbols: `ingenic_ecc_calculate()` / `ingenic_ecc_correct()` are thin wrappers over `ecc->ops`; `of_ingenic_ecc_get()` resolves `ecc-engine` or deprecated `ingenic,bch-controller`; `ingenic_ecc_probe()` allocates the shared `struct ingenic_ecc`, maps registers, fetches ops from DT match data, disables hardware, gets the clock, and stores drvdata.
- Dependencies: depends on OF phandles, platform devices, and an SoC-specific `struct ingenic_ecc_ops`. Consumers must call `ingenic_ecc_release()` after `of_ingenic_ecc_get()`.
- Integration role: decouples the NAND controller driver from hardware-specific ECC register layouts and algorithms.
- Risks: `ingenic_ecc_get()` unconditionally calls `clk_prepare_enable(ecc->clk)` and ignores failures; lifetime is split across `of_find_device_by_node()`, `platform_get_drvdata()`, `put_device()`, and manual clock enable/disable, so misuse by callers would leak references or clocks.
- Study notes: this file is the bridge between DT topology and runtime ECC engine acquisition.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_ecc.h`
- Purpose: internal API contract for Ingenic ECC engines and their NAND consumer.
- Important symbols: `struct ingenic_ecc_params` describes per-step ECC sizing; `struct ingenic_ecc_ops` defines `disable`, `calculate`, and `correct`; `struct ingenic_ecc` holds device, ops, mapped base, clock, and mutex.
- Configuration: APIs are compiled to real functions only when `CONFIG_MTD_NAND_INGENIC_ECC` is enabled; otherwise inline stubs return `-ENODEV` or no-op.
- Dependencies/integration: used both by the common NAND driver and each ECC provider; mutex in `struct ingenic_ecc` is intended to serialize hardware access across callers.
- Risks: header is explicitly internal; callers must not assume availability if Kconfig disables ECC support.
- Study notes: good entry point for understanding the abstraction boundaries before reading the provider drivers.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_nand_drv.c`
- Purpose: main Ingenic JZ47xx NAND controller driver, using NEMC address windows plus optional external ECC hardware.
- Important symbols: `struct jz_soc_info` encodes per-SoC command/address/data offsets and OOB-layout quirks; `struct ingenic_nfc` owns the controller and bank list; `struct ingenic_nand` stores per-chip GPIOs and read/write direction for ECC callbacks. `ingenic_nand_exec_op()` implements the modern `exec_op` interface by asserting a NEMC bank and replaying NAND op instructions.
- ECC/configuration: `ingenic_nand_attach_chip()` computes `chip->ecc.bytes`, binds either host ECC hooks or software ECC, moves BBT markers out of OOB if needed, and installs custom OOB layouts for `qi,lb60` or JZ4725B.
- Dependencies: depends on `linux/jz4780-nemc.h`, child DT nodes per NAND chip, optional `rb` and `wp` GPIOs, and optionally an ECC engine resolved once by `of_ingenic_ecc_get()`.
- Integration role: this is the NAND-facing half of the Ingenic stack; it delegates ECC math to `ingenic_ecc_*()` and low-level bus assertions to the NEMC subsystem.
- Risks: every chip is initialized from child nodes, but GPIO lookup uses the parent `dev`, not the child node directly; multiple child chips could make GPIO/resource binding subtle. The driver defaults `chip->ecc.engine_type = NAND_ECC_ENGINE_TYPE_ON_HOST`, so deferred or missing ECC hardware is a hard dependency unless the core/device tree overrides behavior.
- Study notes: the clean separation is “NEMC bus access here, BCH/RS details elsewhere”; compare OOB-layout handling with the SoC-specific ECC drivers.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4725b_bch.c`
- Purpose: JZ4725B BCH engine provider implementing the `ingenic_ecc_ops` interface.
- Important symbols: register/bitfield macros for BCH control/status; `jz4725b_bch_reset()` validates `params`, programs encode/decode counts, and selects strength 8 via `BCH_BHCR_BSEL`; `jz4725b_calculate()` and `jz4725b_correct()` serialize access with `bch->lock`.
- Dependencies: built as a platform driver matched on `ingenic,jz4725b-bch`; relies on `ingenic_ecc_probe()` for common setup.
- Integration role: exported through DT phandles and consumed by `ingenic_nand_drv.c` via the shared abstraction.
- Risks: only strengths distinguishable via the single `BSEL` bit are handled here; parameter validation rejects oversize count fields but does not expose richer capability metadata. Error correction flips bits directly in `buf[(bit >> 3)]`, so correctness depends on hardware-reported bit numbering.
- Study notes: uses polling rather than interrupts for performance; parity readout handles non-word-aligned ECC byte counts carefully.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4740_ecc.c`
- Purpose: JZ4740 Reed-Solomon style ECC provider for the Ingenic abstraction.
- Important symbols: `jz4740_ecc_reset()` enables/reset/selects RS mode; `jz4740_ecc_calculate()` waits for `ENC_FINISH`, reads parity bytes, and rewrites the known empty-page ECC pattern to all `0xff`; `jz4740_ecc_correct()` loads stored ECC bytes, waits for decode completion, and repairs errors via `jz_nand_correct_data()`.
- Dependencies: matched by `ingenic,jz4740-ecc`, using common probe/setup from `ingenic_ecc_probe()`.
- Integration role: supplies the 4-bit/9-byte ECC engine used by the generic Ingenic NAND driver when attached to JZ4740-class hardware.
- Risks: polling timeout is fixed and local; data feeding into the engine is not shown here, so the empty-page ECC special case is important for interoperability with subpage writes. Correction logic only edits indices within `params->size`, silently ignoring out-of-range reports.
- Study notes: unlike the BCH backends, this driver does not use the shared mutex, so serialization expectations rely on external call discipline or the absence of contention.

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/jz4780_bch.c`
- Purpose: JZ4780 BCH ECC provider implementing the shared Ingenic ECC API.
- Important symbols: `jz4780_bch_reset()` programs block/parity sizes and strength; `jz4780_bch_write_data()` / `...read_parity()` optimize mixed 32-bit and byte accesses; `jz4780_correct()` decodes error count and flips 16-bit masks into the data buffer.
- Dependencies: DT match `ingenic,jz4780-bch`; custom probe wraps `ingenic_ecc_probe()` and forces clock rate to `200 MHz`.
- Integration role: hardware ECC backend for the generic Ingenic NAND controller on JZ4780 systems.
- Risks: `clk_set_rate()` return value is ignored; correction semantics depend on hardware reporting error masks over 16-bit words (`buf[(index * 2) + 0/1]`), so buffer layout assumptions are strict. Timeout path only reports generic `-ETIMEDOUT`.
- Study notes: compared with JZ4725B, this hardware exposes parity size directly instead of separate encode/decode counts.

## `sources/bpf-next/drivers/mtd/nand/raw/intel-nand-controller.c`
- Purpose: Intel LGM external bus NAND controller driver with DMA-backed page I/O and host ECC.
- Important symbols: `struct ebu_nand_controller` combines EBU bus registers, HSNAND engine registers, DMA channels, and one `nand_chip`; `ebu_nand_set_timings()` translates NAND SDR timings into `EBU_BUSCON`; `ebu_nand_trigger()` programs HSNAND page command state; `ebu_dma_start()` runs one DMA transfer with a completion callback.
- ECC/configuration: `ebu_nand_attach_chip()` derives supported ECC strength/size combinations, computes ECC byte count, validates OOB space, fills `nd_para0`, installs a custom OOB layout, and assigns hardware `read_page`/`write_page`.
- Dependencies: requires named MMIO resources `ebunand`, `hsnand`, `nand_csN`, and `addr_selN`, an enabled clock, DMA channels `tx` and `rx`, and a single child NAND node with `reg`.
- Integration role: uses `exec_op` for command/address/data/status traffic, but bypasses that path for full-page ECC transfers using the controller’s dedicated HSNAND engine plus DMA.
- Risks: DMA unmap path is inconsistent: mapping is done against `chan->device->dev` but error cleanup uses `ebu_host->dev`. `chip_np` is released only on error, so success path keeps a reference. `ebu_nand_waitrdy()` passes millisecond values directly to `readl_poll_timeout`, whose timeout parameter is in microseconds, so call sites multiplying by `1000` become important to read carefully.
- Study notes: useful example of a driver that mixes generic `exec_op` support with controller-specific accelerated page operations.

## `sources/bpf-next/drivers/mtd/nand/raw/internals.h`
- Purpose: private raw NAND core header for core/manufacturer helpers, not intended for controller drivers.
- Important symbols: manufacturer ID constants, `struct nand_manufacturer_ops`, `struct nand_manufacturer_desc`, and many internal core helper prototypes. Inline helpers `nand_has_exec_op()`, `nand_check_op()`, `nand_exec_op()`, and `nand_controller_can_setup_interface()` encapsulate controller-op checks.
- Dependencies/integration: includes public `linux/mtd/rawnand.h` and exposes internal symbols used across raw NAND core compilation units.
- Risks: header explicitly warns controller drivers not to include it; any out-of-tree code depending on these internals would be brittle against core refactors.
- Study notes: the inline `nand_exec_op()` path shows the core contract around `op->cs` validation and `check_only` probing.

## `sources/bpf-next/drivers/mtd/nand/raw/loongson-nand-controller.c`
- Purpose: Loongson NAND controller driver implementing the modern NAND op parser plus DMA-backed data transfers.
- Important symbols: `struct loongson_nand_op` is a parsed/controller-friendly representation of a NAND sub-operation; `struct loongson_nand_data` captures SoC-specific register semantics, timing defaults, DMA width, and address packing; `loongson_nand_op_parser` defines accepted op shapes for read-id, status, zero-length command sequences, and page data operations.
- Dependencies: uses regmap over controller MMIO, one DMA channel named `rxtx`, SoC match data for LS1B/LS1C/LS2K variants, and a single child NAND node. Some variants need extra DMA-routing setup via `ls2k1000_nand_apbdma_config()`.
- Integration role: bridges raw NAND’s `nand_operation` model to controller-native register programming and DMA execution; `attach_chip` programs cell-size/timing registers after identification.
- Risks: the driver only accepts a narrow command set/sequence set in `loongson_nand_check_op()`, so unsupported NAND op patterns will fail early. DMA path rejects unaligned subpage writes (`-EOPNOTSUPP`) and uses a bounce buffer only for reads. `dev_err()` for unsupported chip size prints `%u` with `mtd->writesize` but labels it as MB in the preceding field, which is only a logging mismatch.
- Study notes: strong example of `nand_op_parser_exec_op()` usage and of separating data-bearing subops from command-only/status/read-id cases.

## `sources/bpf-next/drivers/mtd/nand/raw/lpc32xx_mlc.c`
- Purpose: driver for the LPC32xx MLC NAND controller, using controller-managed auto encode/decode and optional DMA.
- Important symbols: `struct lpc32xx_nand_host` stores clock, IRQ completions for NAND/controller readiness, optional DMA resources, and scratch buffers; `lpc32xx_nand_setup()` resets/configures timing and interrupts; `lpc32xx_read_page()` and `lpc32xx_write_page_lowlevel()` operate in 512-byte subpages using controller auto-decode/encode commands.
- ECC/configuration: on-host ECC only in `lpc32xx_nand_attach_chip()`, fixed at 512-byte steps, strength 4, 10 ECC bytes per step; custom OOB layout places ECC bytes at the end of each 16-byte chunk. Static BBT descriptors reserve absolute flash pages and avoid OOB markers.
- Dependencies: requires DT timing properties (`nxp,tcea-delay`, `nxp,busy-delay`, etc.), one IRQ, clock, optional WP GPIO, and optionally DMA. It still uses legacy NAND hooks (`cmd_ctrl`, `dev_ready`, `waitfunc`).
- Integration role: older-style raw NAND driver that relies on legacy callbacks rather than `exec_op`, but still uses `attach_chip` to finalize ECC setup.
- Risks: `use_dma` is a global runtime knob left disabled by default due to documented performance loss; `write_oob` is effectively unsupported because automatic ECC conflicts with pure OOB writes; BBT pages are hard-coded. DMA completion waits do not check timeout return values beyond proceeding.
- Study notes: the comments are unusually valuable here; they explain why DMA is disabled and how the controller’s internal buffering dominates transfer cost.

## `sources/bpf-next/drivers/mtd/nand/raw/lpc32xx_slc.c`
- Purpose: LPC32xx SLC NAND driver with syndrome-style hardware ECC support and DMA-assisted transfers.
- Important symbols: `lpc32xx_nand_setup()` programs SLC timing; `lpc32xx_xfer()` is the central DMA+ECC transfer routine for whole data areas; `lpc32xx_nand_read_page_syndrome()` / `...write_page_syndrome()` combine DMA data transfer with OOB ECC extraction/injection; `lpc32xx_slc_ecc_copy()` converts controller ECC words into NAND-stored 3-byte Hamming codes.
- ECC/configuration: on-host ECC only, fixed at 256-byte steps, strength 1, 3 ECC bytes per step, placement `NAND_ECC_PLACEMENT_INTERLEAVED`; small-page devices get a special OOB layout and custom BBT descriptors to avoid ECC overlap.
- Dependencies: DT timing properties (`nxp,wdr-clks`, `nxp,wwidth`, etc.), clock, optional WP GPIO, DMA channel `rx-tx` or platform-data fallback filter, and legacy raw NAND hooks.
- Integration role: provides the SLC counterpart to the LPC32xx MLC driver; unlike the MLC block it performs syndrome correction in software using controller-generated ECC bytes and `rawnand_sw_hamming_correct`.
- Risks: no interrupt-driven readiness path is used here; DMA setup/config is repeated during transfers, and completion timeouts are not deeply validated. The driver allocates a fixed 4 KiB data buffer plus ECC workspace, so huge-page assumptions deserve attention when studying supported geometries.
- Study notes: this file is a hybrid design: hardware computes syndrome/ECC, but correction uses generic software Hamming logic after converting the controller’s ECC format.
