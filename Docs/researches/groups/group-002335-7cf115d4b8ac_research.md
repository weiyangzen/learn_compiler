## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_base.c`
- Generic OneNAND MTD core: probes geometry/features, installs `mtd_info` method table, manages device state/locking, BufferRAM caching, read/write/OOB/erase/lock paths, bad-block interactions, panic write, and optional OTP/Flex-OneNAND handling. `onenand_scan()` and `onenand_release()` are the main exported lifecycle entry points.
- Key symbols/config: module params `flex_bdry[]` and `otp`; OOB layout providers for 32/64/128-byte OOB; address/command helpers such as `onenand_block_address()`, `onenand_command()`, `onenand_wait()`; read/write flows `onenand_*_ops_nolock()`; Flex-specific geometry/boundary code; feature detection in `onenand_check_features()`; exported helpers `onenand_addr()` and `flexonenand_region()`. Platform glue overrides behavior through `struct onenand_chip` hooks (`read_word`, `write_word`, `wait`, `read_bufferram`, `mmcontrol`, `enable`, `disable`, `scan_bbt`, etc.).
- Risks/study notes: this file is highly stateful and branchy across DDP/2-plane/MLC/Flex/OTP modes, so geometry and BufferRAM bookkeeping are the main correctness hotspots; error paths often collapse to `-EIO` after logging; Flex boundary changes can change visible erase regions/device size at runtime, so study `flexonenand_*`, `onenand_update/check/invalidate_bufferram()`, and the `FL_*` state transitions first.

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_bbt.c`
- RAM-only OneNAND bad-block-table support: scans OOB markers, builds `bbm->bbt`, and supplies `isbad_bbt()` to the generic core. `onenand_default_bbt()` allocates `struct bbm_info` and chooses the default pattern.
- Important symbols: `create_bbt()`, `onenand_memory_bbt()`, `onenand_isbad_bbt()`, `onenand_scan_bbt()`, `largepage_memorybased`; 2 bits per block are stored, with table size derived from `chipsize >> (erase_shift + 2)`. It depends on core exports like `onenand_bbt_read_oob()`, `onenand_block()`, and Flex region stepping.
- Risks/study notes: only RAM BBT construction is visible here, not on-flash persistence; `create_bbt()` uses `scanlen = 0`, so the buffer indexing logic is non-obvious and worth rechecking carefully during maintenance; Flex stepping uses erase-region geometry rather than a fixed shift.

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_omap2.c`
- OMAP2/3 glue for the generic OneNAND core: sets up controller-specific wait logic, optional GPIO-backed interrupt completion, optional DMA BufferRAM transfers, timing optimization via GPMC, then delegates flash semantics to `onenand_scan()`.
- Important symbols/config: `struct omap2_onenand`, `omap2_onenand_wait()`, `omap2_onenand_{read,write}_bufferram()`, `omap2_onenand_set_cfg()`, DT compatible `"ti,omap2-onenand"`, and `gpmc_omap_onenand_set_timings()`. Probe wires `mtd.priv = &onenand`, may override `wait` and BufferRAM hooks, then registers the MTD device.
- Risks/study notes: DMA silently falls back to PIO on alignment/mapping/panic-write constraints; `omap2_onenand_get_freq()` returns `54` MHz but the latency switch handles `56`, which looks suspicious; write DMA maps with `dma_map_single()` but unmaps with `dma_unmap_page()`, so the DMA lifetime/API pairing deserves scrutiny.

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_samsung.c`
- Samsung controller glue for S3C64XX/S5PC1XX: S3C64XX emulates pseudo-BufferRAM through controller command windows, while S5PC110 mainly reuses generic logic but adds DMA-assisted reads and Samsung-specific wait/lock behavior.
- Important symbols/config: `struct s3c_onenand`, SoC split via `enum soc_type`, controller register/DMA constants, `s3c_onenand_{readw,writew,wait,command}()`, `s5pc110_read_bufferram()`, `s3c_unlock_all()`, and `s3c_onenand_setup()`. It depends on `samsung.h`, platform resources, and `onenand_scan()`.
- Risks/study notes: global static `onenand` makes the driver effectively single-instance; several “illegal access” cases only log and continue; S5PC110 IRQ DMA path waits for completion but always returns success, so timeout/error propagation is weak; PM hooks bypass the generic `onenand_suspend()/resume()` path.

## `sources/bpf-next/drivers/mtd/nand/onenand/samsung.h`
- Hardware ABI header for the Samsung OneNAND controller block: register offsets, reset modes, interrupt/error bits, and the transfer-spare flag used by `onenand_samsung.c`.
- Important symbols: `*_OFFSET` register addresses, `ONENAND_MEM_RESET_*`, status bits like `LOCKED_BLK`, `LOAD_CMP`, `ERS_FAIL`, `LD_FAIL_ECC_ERR`, and `TSRF`.
- Risks/study notes: this file is pure register-contract surface, so correctness depends entirely on callers using the right controller-vs-device register space and interpreting bit meanings consistently.

## `sources/bpf-next/drivers/mtd/nand/qpic_common.c`
- Shared Qualcomm QPIC DMA/BAM infrastructure: allocates controller-side buffers/state, builds BAM or ADM DMA descriptors for register/data traffic, submits descriptor chains, and tears them down. This is controller-common plumbing, not chip protocol logic.
- Important symbols/config: `qcom_nandc_alloc()/unalloc()`, `qcom_alloc_bam_transaction()`, `qcom_prepare_bam_async_desc()`, `qcom_prep_{bam,adm}_dma_desc*()`, `qcom_{read,write}_{reg,data}_dma()`, `qcom_submit_descs()`, `struct bam_transaction`, `struct desc_info`, and `supports_bam` branching from `nandc->props`.
- Risks/study notes: BAM bookkeeping is position-driven and easy to desynchronize; descriptor ownership spans mapping, DMA submission, callback completion, and list cleanup, so partial-failure handling is the main thing to audit; `qcom_alloc_bam_transaction()` manually carves one allocation into several arrays, so any size math drift would be severe.

## `sources/bpf-next/drivers/mtd/nand/raw/Kconfig`
- Build-time feature matrix for the raw NAND subsystem: `MTD_RAW_NAND` enables the raw NAND core/ECC stack, and the rest of the file exposes controller-specific driver options and dependencies.
- Important symbols/config: `config MTD_RAW_NAND`, controller entries such as `MTD_NAND_OMAP2`, `MTD_NAND_QCOM`, `MTD_NAND_ARASAN`, `MTD_NAND_GPIO`, plus helper configs like `MTD_NAND_OMAP_BCH` and `MTD_NAND_OMAP_BCH_BUILD`. Dependencies encode architecture, DMA, OF, clock, and helper-library requirements.
- Risks/study notes: this file determines which objects in `raw/Makefile` can ever build; some drivers have secondary config gates or implied helper modules, so debugging “missing driver” issues starts here.

## `sources/bpf-next/drivers/mtd/nand/raw/Makefile`
- Raw NAND build wiring: maps Kconfig symbols to controller objects/subdirectories and defines the composition of the core `nand.o` aggregate.
- Important symbols/config: `obj-$(CONFIG_MTD_RAW_NAND) += nand.o`, per-controller assignments like `obj-$(CONFIG_MTD_NAND_QCOM) += qcom_nandc.o`, `obj-$(CONFIG_MTD_NAND_ARASAN) += arasan-nand-controller.o`, and `nand-objs := nand_base.o ... nand_toshiba.o`.
- Risks/study notes: this is the integration map between Kconfig and compiled objects; OneNAND is notably outside this raw NAND subtree, so repository readers need to keep the raw NAND vs OneNAND split in mind.

## `sources/bpf-next/drivers/mtd/nand/raw/ams-delta.c`
- GPIO-bitbanged raw NAND controller for the Amstrad E3/Delta: implements the modern `exec_op()` interface by driving CLE/ALE/NCE/NRE/NWE/data GPIOs directly, then uses the generic raw NAND core for scan/register/cleanup.
- Important symbols/config: `struct gpio_nand`, `gpio_nand_exec_op()`, `gpio_nand_{read,write}_buf()`, `gpio_nand_setup_interface()`, `gpio_nand_attach_chip()`, and the platform/of probe path that acquires GPIO descriptors and optionally board-specific probe hooks. Default ECC engine is set to software, with Hamming chosen if the chip left the algo unspecified.
- Risks/study notes: timing is only modeled through `tRP`/`tWP` `ndelay()` pulses, so the electrical contract is simplistic; write-protect is intentionally released before `nand_scan()` because the core lacks a better hook; if GPIO discovery/probe hooks do not fully populate read/write methods, probe aborts with “incomplete device configuration”.

## `sources/bpf-next/drivers/mtd/nand/raw/arasan-nand-controller.c`
- Full raw NAND controller driver for Arasan/Xilinx hardware: uses the `nand_op_parser` framework to translate generic operations into controller register programs, handles native/GPIO chip selects, DMA-based page transfers, timing/clock selection, and optional on-host BCH ECC.
- Important symbols/config: `struct anfc_op`, `struct anand`, `struct arasan_nfc`; parser/executor path `anfc_parse_instructions()`, `anfc_exec_op()`, `anfc_op_parser`; target/timing selection in `anfc_select_target()` and `anfc_setup_interface()`; HW ECC init in `anfc_init_hw_ecc_controller()`; child-chip DT bring-up in `anfc_chip_init()`/`anfc_chips_init()`. DT compatibles are `"xlnx,zynqmp-nand-controller"` and `"arasan,nfc-v3p10"`.
- Risks/study notes: the read path explicitly distrusts hardware BCH uncorrectable reporting and re-decodes syndromes in software, which is a major behavioral detail; the controller only accepts parser patterns it knows, and it deliberately rejects generic `CMD + DATA_IN` operations except `STATUS`; GPIO-CS mode requires one spare native CS, so CS topology in DT is part of functional correctness.

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/Makefile`
- Minimal build glue for the Atmel raw NAND stack: enabling `CONFIG_MTD_NAND_ATMEL` builds both the controller module and the PMECC helper module.
- Important symbols/config: `obj-$(CONFIG_MTD_NAND_ATMEL) += atmel-nand-controller.o atmel-pmecc.o`, with `atmel-nand-controller-objs := nand-controller.o` and `atmel-pmecc-objs := pmecc.o`.
- Risks/study notes: no runtime logic is visible here; the main value is understanding that PMECC is built alongside the controller rather than being an optional separate Kconfig in this file.
