## `sources/bpf-next/drivers/mtd/nand/raw/diskonchip.c`
- Purpose: legacy M-Systems DiskOnChip raw NAND driver for DoC 2000, Millennium, and Millennium Plus; bridges odd ASIC command/ECC/partition behavior into the generic NAND/MTD stack.
- Important symbols/config: `struct doc_priv` carries controller state, chip/floor selection, RS decoder, media-header pages, and a `late_init` hook; module params control probing, dword reads, autopartitioning, ECC failure suppression, and writable BBT behavior.
- Core logic: separate `exec_op` paths for DoC 2000/Millennium (`doc200x_exec_op`) and Millennium Plus (`doc2001plus_exec_op`); custom hardware ECC enable/calc/correct path uses `doc_ecc_decode()` plus lib/rslib Reed-Solomon decoding.
- Integration role: runs `nand_scan()`, then defers bad-block-table/media-header/partition setup through `nftl_scan_bbt()` or `inftl_scan_bbt()` based on detected model; exposes MTD partitions via `mtd_device_register()`.
- Dependencies: generic raw NAND core, MTD partition helpers, `doc2000.h` register macros, INFTL/NFTL header formats, RS library, MMIO helpers.
- Risks/study notes: probe is heuristic and writes controller reset state during detection; partition discovery mutates NAND/MTD erase geometry after `nand_scan()`; INFTL multi-floor support is explicitly unsupported; ECC/BBT/media-header handling is tightly tied to legacy on-flash layout assumptions.

## `sources/bpf-next/drivers/mtd/nand/raw/fsl_elbc_nand.c`
- Purpose: Freescale eLBC FCM NAND controller driver using the legacy `cmdfunc` NAND interface and controller-managed page/OOB buffers.
- Important symbols/config: `struct fsl_elbc_mtd` is per-chip/bank state; `struct fsl_elbc_fcm_ctrl` is shared controller state with buffer cursoring, status, MDR/FMR bookkeeping, and per-bank chip pointers.
- Core logic: `fsl_elbc_cmdfunc()` translates NAND commands into FIR/FCR/FBAR/FPAR/FBCR programming; `fsl_elbc_run_command()` triggers LSOR and waits for IRQ completion; HW ECC page read/write hooks (`fsl_elbc_read_page()`, `fsl_elbc_write_page()`) rely on controller ECC and `LTECCR`.
- Integration role: probe matches a DT resource to an eLBC bank, initializes shared controller once, calls `nand_scan()`, then registers partitions via `mtd_device_parse_register()`.
- Dependencies: `asm/fsl_lbc.h` register definitions, global `fsl_lbc_ctrl_dev`, NAND core BBT support, OF/platform resource lookup, interrupt-driven local bus controller state.
- Risks/study notes: only 512/2048-byte page sizes are accepted; multi-chip-per-bank is unsupported; ECC correction accounting is coarse (`max_bitflips` becomes 1 when LTECCR reports corrected sectors); write path depends on exact SEQIN/PAGEPROG buffer indexing.

## `sources/bpf-next/drivers/mtd/nand/raw/fsl_ifc_nand.c`
- Purpose: Freescale IFC NAND controller driver, similar in shape to eLBC but using IFC-specific FIR/FCR/runtime/global register blocks and stronger hardware ECC modes.
- Important symbols/config: `struct fsl_ifc_mtd` stores bank/buffer mapping; global/shared `ifc_nand_ctrl` tracks active transfer state, ECC-read mode, max bitflips, and per-bank chip pointers.
- Core logic: `fsl_ifc_cmdfunc()` emits IFC command sequences for read/program/erase/status/param; `fsl_ifc_run_command()` starts the NAND machine, waits for controller events, and harvests ECC status from `nand_eccstat[]`; `check_erased_page()` compensates for erased-page false uncorrectables.
- Integration role: probe resolves DT resource to IFC chip-select bank, sets up interrupts/events, scans NAND, and registers parsed partitions; attach chooses HW ECC from CSOR decode bits or falls back to software Hamming.
- Dependencies: `linux/fsl_ifc.h`, controller-global `fsl_ifc_ctrl_dev`, OF resource matching, raw NAND core, `readx_poll_timeout()` for SRAM init on newer IFC versions.
- Risks/study notes: shared global controller state means concurrency is controller-wide; page size/buffer geometry comes from CSOR and affects `bufnum_mask`; removed path decrements `counter`, but probe does not visibly increment it in this file, so lifetime accounting is worth checking in the wider subsystem.

## `sources/bpf-next/drivers/mtd/nand/raw/fsl_upm.c`
- Purpose: minimal NAND controller driver for Freescale UPM-backed memory interfaces, using generic `exec_op` rather than legacy callbacks.
- Important symbols/config: `struct fsl_upm_nand` bundles `nand_controller`, chip, UPM descriptor, MMIO base, per-chip ready/busy GPIOs, and address-line chip-select offsets.
- Core logic: `func_exec_instr()` maps NAND op instructions onto UPM command/address patterns plus direct byte I/O; ready/busy waits use GPIO if present, else software polling; `fun_exec_op()` selects the target chip via `op->cs`.
- Integration role: DT-driven probe discovers UPM offsets and optional multi-chip address-line mapping, initializes software Hamming ECC defaults, runs `nand_scan()`, and registers one MTD device.
- Dependencies: `asm/fsl_lbc.h` UPM helpers (`fsl_upm_find`, `fsl_upm_run_pattern`), OF properties for offsets/chip mapping, GPIO descriptors.
- Risks/study notes: only bytewise data transfer is implemented; no controller-side ECC acceleration; only the first child flash node is bound; multi-chip support depends entirely on address-offset property correctness.

## `sources/bpf-next/drivers/mtd/nand/raw/fsmc_nand.c`
- Purpose: ST FSMC NAND driver supporting direct and DMA data moves plus two hardware ECC schemes: older 1-bit Hamming and newer rev>=8 BCH8-style correction metadata.
- Important symbols/config: `struct fsmc_nand_data` tracks bank/MMIO windows, DMA channels, clock, controller, and per-device timing table; DT can set `bank-width`, `bank`, `nand-skip-bbtscan`, and raw timing bytes.
- Core logic: `fsmc_exec_op()` handles generic NAND ops over command/address/data apertures; `fsmc_setup_interface()` derives controller timings from SDR timings; ECC paths split between `fsmc_read_hwecc_ecc1()/fsmc_correct_ecc1()` and `fsmc_read_page_hwecc()/fsmc_bch8_correct_data()`.
- Integration role: probe maps named resources (`nand_data`, `nand_addr`, `nand_cmd`, `fsmc_regs`), optionally acquires DMA memcpy channels, scans NAND, and registers a single MTD device; suspend/resume reapply timings and reset NAND.
- Dependencies: AMBA-style ID decoding for revision gating, DMAEngine memcpy path, NAND software Hamming helper, raw NAND interface setup, clock API.
- Risks/study notes: DMA mode depends on `host->mode` but this file does not show where it is selected; BCH8 correction is tightly coupled to controller-specific ECC register packing; OOB layout support is limited to listed OOB sizes; erased-page handling in BCH path is heuristic (`count_written_bits`).

## `sources/bpf-next/drivers/mtd/nand/raw/gpio.c`
- Purpose: generic GPIO-assisted NAND driver for simple memory-mapped data I/O with GPIO control lines (`CLE`, `ALE`, optional `NCE`, `RDY`, `NWP`).
- Important symbols/config: `struct gpiomtd` combines the controller, data MMIO region, optional sync MMIO region for ARM ordering, platform/DT config, and GPIO descriptors.
- Core logic: `gpio_nand_exec_op()` toggles chip-enable around a generic NAND operation; `gpio_nand_exec_instr()` maps command/address/data/wait instructions to GPIO changes plus `writeb`/`ioread*_rep`/`iowrite*_rep`; ECC defaults to software Hamming in `gpio_nand_attach_chip()`.
- Integration role: probe pulls options from DT or platform data, acquires GPIOs/resources, sets default soft ECC engine, scans one chip, optionally adjusts static partitions, and registers the MTD device.
- Dependencies: `linux/mtd/nand-gpio.h` platform data, GPIO descriptor API, OF properties like `bank-width`, `chip-delay`, and optional `gpio-control-nand,io-sync-reg`.
- Risks/study notes: correctness on ARM may depend on the optional sync register; there is no controller-side ECC or timing negotiation; chip-enable/write-protect semantics rely on board wiring and descriptor polarity.

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/Makefile`
- Purpose: Kbuild entry for the GPMI NAND driver subtree.
- Important symbols/config: `obj-$(CONFIG_MTD_NAND_GPMI_NAND) += gpmi-nand.o`.
- Integration role: builds the composite `gpmi-nand.o` object when the corresponding Kconfig symbol is enabled.
- Dependencies: normal kernel multi-object build rules; the directory’s other `.c` files are expected to be pulled into `gpmi-nand.o` elsewhere by Kbuild object aggregation.
- Risks/study notes: this file is intentionally minimal; feature gating is entirely through `CONFIG_MTD_NAND_GPMI_NAND`.

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/bch-regs.h`
- Purpose: register and bitfield definitions for the Freescale BCH block used by the GPMI NAND driver.
- Important symbols/config: control/status register offsets (`HW_BCH_CTRL`, `HW_BCH_STATUS0`, layout registers), interrupt bits, and layout field encoders such as `BF_BCH_FLASH0LAYOUT0_*` and `BF_BCH_FLASH0LAYOUT1_*`.
- Integration role: lets `gpmi-nand.c` program BCH page geometry and interrupts without open-coded shifts/masks.
- Dependencies: expects `GPMI_IS_MX6(x)` to be available for MX6-vs-older field-width differences; no standalone logic.
- Risks/study notes: layout field macros encode SoC-specific packing differences, especially ECC width and GF14 flags; misuse would corrupt BCH geometry programming rather than fail loudly.

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.c`
- Purpose: full-featured i.MX/Freescale GPMI NAND controller driver with BCH ECC, DMA-driven operation chaining, boot-ROM bad-block handling, dynamic geometry selection, and runtime PM.
- Important symbols/config: `struct gpmi_nand_data` state is defined in the companion header; per-SoC `gpmi_devdata_*` tables capture clock sets, max BCH strength, EDO support, and reset quirks; `gpmi_nand_controller_ops` wires `attach_chip`, `setup_interface`, and `exec_op`.
- Core logic: `gpmi_nfc_exec_op()` converts generic NAND operations into chained MXS DMA PIO/data descriptors, optionally with BCH encode/decode; geometry is derived by `legacy_set_geometry()`, `set_geometry_by_ecc_info()`, or `set_geometry_for_large_oob()`; ECC read/write/raw paths handle inline ECC layout and bad-block-marker swapping/transcription.
- Integration role: probe acquires registers/IRQ/DMA/clocks, initializes/reset GPMI+BCH, scans NAND, creates BBT, and registers MTD; suspend/resume reinitialize blocks and mark timings dirty for reapply.
- Dependencies: MXS DMA engine, runtime PM, pinctrl PM, platform resources named `gpmi-nand`/`bch`, BCH/GPMI register headers, NAND core raw/ECC/BBT helpers, OF match data for SoC quirks.
- Risks/study notes: highly stateful path with shared DMA buffering and only one data instruction supported per op; BCH geometry/block-mark logic is the hardest area to study and is central to correctness; MX23 boot transcription and reset errata handling materially change behavior; subpage read is only enabled on certain SoCs and byte-aligned ECC parity.

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.h`
- Purpose: shared type/macrology header for the GPMI NAND driver.
- Important symbols/config: `struct resources`, `struct bch_geometry`, `struct boot_rom_geometry`, `struct gpmi_devdata`, `struct gpmi_nfc_hardware_timing`, `struct gpmi_transfer`, and `struct gpmi_nand_data`; status constants and SoC classifier macros (`GPMI_IS_MX23`, `GPMI_IS_MX6`, etc.).
- Integration role: centralizes controller state layout used across probe, timing, DMA, ECC, and PM code in `gpmi-nand.c`.
- Dependencies: raw NAND core, platform device APIs, DMA mapping/engine types.
- Risks/study notes: fields like `ecc_for_meta`, `block_mark_*`, and `transfers[]` explain several non-obvious algorithms in the `.c` file; SoC-type macros gate register-field interpretation in both BCH and GPMI helpers.

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-regs.h`
- Purpose: register map and bitfield helpers for the GPMI controller block.
- Important symbols/config: offsets for CTRL/ECC/TIMING/STAT/DEBUG registers and encoder macros such as `BF_GPMI_CTRL0_*`, `BF_GPMI_ECCCTRL_*`, `BF_GPMI_CTRL1_*`, and timing field helpers.
- Integration role: used by `gpmi-nand.c` to construct DMA PIO words, program timing registers, configure BCH mode, and interpret READY/BUSY status.
- Dependencies: some field macros depend on `GPMI_IS_MX23(x)` and related type predicates for chip-specific bit layouts.
- Risks/study notes: this header encodes subtle MX23 vs MX28+ differences (`LOCK_CS`, chip-select width, READY source); errors here would manifest as broken command sequencing or timing rather than compile-time failures.
