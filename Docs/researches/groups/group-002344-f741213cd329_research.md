## `sources/bpf-next/drivers/mtd/nand/raw/sh_flctl.c`
Implements the SuperH/Renesas FLCTL raw NAND controller as a legacy `nand_chip` driver with optional host-side 4-bit ECC and optional FIFO DMA.

- Core flow is split between low-level register helpers (`set_addr`, `set_cmd_regs`, FIFO wait/read/write helpers, `start_translation`) and high-level NAND command handlers (`flctl_cmdfunc`, `execmd_read_page_sector`, `execmd_write_page_sector`, OOB variants).
- ECC support is hard-coded around 512-byte steps, 10 ECC bytes, strength 4, with custom OOB layouts and bad-block patterns (`flctl_4secc_*`, `flctl_chip_attach_chip`); small-page and large-page devices get different OOB placement.
- DMA is optional and platform-data-driven (`flctl_setup_dma`), only enabled if both TX/RX slave IDs exist; failures intentionally fall back to PIO in `read_fiforeg`/`write_ec_fiforeg`.
- Integration points are Linux MTD raw NAND legacy callbacks (`read_byte`, `read_buf`, `write_buf`, `select_chip`, `cmdfunc`), runtime PM, and a minimal DT match table (`renesas,shmobile-flctl-sh7372`) converted into `sh_flctl_platform_data`.
- Main risks: old-style command engine with many busy-wait loops and fixed timeouts, ECC correction mutates `done_buff` in place, empty-page detection for uncorrectable ECC is heuristic, and DMA setup is all-or-nothing with limited recovery beyond channel release.

## `sources/bpf-next/drivers/mtd/nand/raw/sharpsl.c`
Board-specific NAND driver for Sharp SL devices, built around simple MMIO control lines and small hardware Hamming ECC support.

- `struct sharpsl_nand` wraps a `nand_controller`, `nand_chip`, and one mapped I/O region; register definitions are local (`ECC*`, `FLASHIO`, `FLASHCTL`).
- `sharpsl_nand_hwcontrol` translates generic NAND control bits into board-specific `FLASHCTL` wiring; `sharpsl_nand_dev_ready` samples `FLRYBY`.
- ECC is only attached when the chip requests `NAND_ECC_ENGINE_TYPE_ON_HOST`; `sharpsl_attach_chip` sets 256-byte steps, 3 ECC bytes, strength 1, hardware reset via `ECCCLRR`, and software correction via `rawnand_sw_hamming_correct`.
- Probe depends entirely on platform data (`struct sharpsl_nand_platform_data`) for OOB layout, bad-block pattern, partition parsers, and partitions; there is no DT support in this file.
- Risks: entirely legacy-callback based, manual `ioremap`/`iounmap`/`kfree`, no explicit suspend/runtime PM, and ECC/status logic is tightly coupled to this board register block.

## `sources/bpf-next/drivers/mtd/nand/raw/sm_common.c`
Provides shared SmartMedia/xD registration, ID tables, OOB layouts, and bad-block marking helpers for drivers that expose those media types.

- Defines two OOB layout families: normal SmartMedia/xD 512-byte sector layout (`oob_sm_ops`) and a compatibility compromise for 256-byte small-page devices (`oob_sm_small_ops`).
- `sm_block_markbad` writes a packed `struct sm_oob` via `mtd_write_oob`, setting only `block_status = 0x0F`; this bypasses generic NAND bad-block handling.
- Supplies separate flash-ID tables for SmartMedia and xD (`nand_smartmedia_flash_ids`, `nand_xd_flash_ids`), including `NAND_BROKEN_XD` flags on larger xD parts.
- `sm_attach_chip` programs bad-block position semantics and OOB layout; `sm_register_device()` skips BBT scan, uses `nand_scan_with_ids()`, and directly registers the MTD.
- Risks: behavior is intentionally format-specific rather than generic NAND-safe, small-page handling is explicitly non-compliant with real SmartMedia layout rules, and callers must accept that the helper owns bad-block conventions.

## `sources/bpf-next/drivers/mtd/nand/raw/sm_common.h`
Header for SmartMedia/xD helpers and on-flash OOB interpretation.

- `struct sm_oob` documents the packed 16-byte spare-area ABI, including status bytes, two LBA copies, and two ECC triplets.
- Constants define sector/OOB geometry assumptions: `SM_SECTOR_SIZE = 512`, `SM_OOB_SIZE = 16`, `SM_SMALL_PAGE = 256`, `SM_SMALL_OOB_SIZE = 8`, and max zone sizing.
- Exposes `sm_register_device(struct mtd_info *mtd, int smartmedia)` as the public entry point used by media-specific drivers.
- Inline helpers encode format rules rather than controller rules: `sm_sector_valid()` and `sm_block_valid()` use Hamming weight thresholds; `sm_block_erased()` checks for an all-`0xFF` packed OOB pattern.
- Study note: this header is the semantic contract behind `sm_common.c`; the helper logic assumes the packed layout exactly matches what controllers write/read.

## `sources/bpf-next/drivers/mtd/nand/raw/socrates_nand.c`
Simple OF-based NAND controller driver for the Socrates board FPGA interface.

- The hardware model is minimal: one MMIO register window where command/address/read/write operations are encoded into a 32-bit word using `FPGA_NAND_CMD_*`, `FPGA_NAND_ENABLE`, and `FPGA_NAND_DATA_SHIFT`.
- Legacy callbacks (`cmd_ctrl`, `read_byte`, `read_buf`, `write_buf`, `dev_ready`) are thin wrappers over `out_be32()`/`in_be32()` and a `FPGA_NAND_BUSY` status bit.
- `socrates_attach_chip` only supplies a default software Hamming algorithm when the chip requests soft ECC without an explicit algo.
- Integration is standard platform/DT MTD flow: `of_iomap`, `nand_controller_init`, `nand_scan`, `mtd_device_register`; compatible is `abb,socrates-nand`.
- Risks: no hardware ECC, no DMA/interrupt use, no explicit partition parsing, and command/data protocol is encoded ad hoc in register writes so portability depends entirely on this FPGA contract.

## `sources/bpf-next/drivers/mtd/nand/raw/stm32_fmc2_nand.c`
Large STM32 FMC2 NAND controller driver supporting exec-op, SDR timing setup, Hamming/BCH ECC, sequencer mode, DMA, IRQ-driven completion, and multiple chip selects.

- The driver models controller-wide state in `struct stm32_fmc2_nfc` and per-chip wiring/timings in `struct stm32_fmc2_nand`; register programming is heavily abstracted via `regmap` and many `FMC2_*` bitfield macros.
- ECC handling is central: `stm32_fmc2_nfc_attach_chip` requires `NAND_ECC_ENGINE_TYPE_ON_HOST`, chooses a valid configuration from `stm32_fmc2_nfc_ecc_caps`, sets OOB layout after reserving a 2-byte BBM, and selects either polling callbacks or sequencer+DMA callbacks.
- Fast-path page I/O uses the FMC2 sequencer plus three DMA streams (`tx`, `rx`, `ecc`): `stm32_fmc2_nfc_rw_page_init`, `stm32_fmc2_nfc_xfer`, `stm32_fmc2_nfc_seq_read_page`, `stm32_fmc2_nfc_seq_write_page`, with IRQ state tracking split between sequencer and BCH events.
- DT parsing is strict: exactly one NAND child, explicit `reg` CS assignments, optional per-chip WP GPIO, and SoC-specific limits via `stm32_fmc2_nfc_data` (`max_ncs`, optional `set_cdev` logic for MP1 vs MP25 topologies).
- Main risks: high complexity across DMA/IRQ/ECC/timing paths, several fallback paths with partial resource setup, sequencing depends on exact ECC byte offsets in OOB, and suspend/resume must reconstruct controller state and reset chips correctly.

## `sources/bpf-next/drivers/mtd/nand/raw/sunxi_nand.c`
Feature-rich Allwinner NAND controller driver with exec-op support, timing negotiation, HW ECC, randomizer support, variable protected OOB/user-data handling, and optional DMA/MDMA.

- Architecture is split between controller capabilities (`struct sunxi_nfc_caps`), controller runtime (`struct sunxi_nfc`), and per-chip state (`struct sunxi_nand_chip`); SoC differences are table-driven through `sunxi_nfc_*_caps`.
- ECC path is the core of the file: `sunxi_nand_hw_ecc_ctrl_init` derives step size/strength/bytes, optionally maximizes strength, allocates per-step user-data sizing, installs custom OOB layout, and chooses DMA or PIO page/subpage callbacks.
- The controller-specific protected OOB model is unusual: each ECC step has user-data bytes preceding ECC bytes, accessed through `USER_DATA` registers and optionally `USER_DATA_LEN`; helpers like `sunxi_get_oob_offset`, `sunxi_nfc_hw_ecc_get_prot_oob_bytes`, and `sunxi_nfc_hw_ecc_set_prot_oob_bytes` define the effective ABI.
- Scrambling/randomizer support is first-class: fixed seed tables, per-page/per-ECC-step seed derivation, BBM de-randomization/re-randomization, and wrapped read/write helpers ensure erased-page heuristics work despite scrambling.
- Main risks: very large state space across SoCs, ECC sizes, randomizer, DMA/PIO, and variable OOB layouts; erased-page fallback logic is subtle; and callers relying on generic OOB assumptions can easily be wrong here.

## `sources/bpf-next/drivers/mtd/nand/raw/technologic-nand-controller.c`
Tiny exec-op NAND controller driver for Technologic Systems TS72xx boards using address-line tricks for control and busy sensing.

- `struct ts72xx_nand_data` keeps one controller/chip pair plus three derived MMIO windows: base data, control address line, and busy address line.
- The controller has no legacy callback layer; it implements `nand_controller_ops.exec_op` directly through `ts72xx_nand_exec_instr`, mapping each NAND instruction to `iowrite8[_rep]`, `ioread8[_rep]`, or `readb_poll_timeout`.
- ECC policy is deliberately simple: `ts72xx_nand_attach_chip` rejects on-host ECC and forces software Hamming when soft ECC is selected or unspecified.
- Probe expects exactly one child flash node beneath the controller fwnode, sets default ECC engine to soft, runs `nand_scan`, and registers partitions via `mtd_device_parse_register`.
- Risks: no multi-chip support, no DT parsing beyond “single child exists”, likely bug-prone lifetime handling around fwnodes (`probe` grabs child, `remove` puts controller fwnode instead), and no hardware ECC path.

## `sources/bpf-next/drivers/mtd/nand/raw/tegra_nand.c`
NVIDIA Tegra NAND controller driver with exec-op parsing for simple commands and DMA-backed full-page transfers with RS or BCH hardware ECC.

- State is split between controller-wide DMA/IRQ/runtime-PM state (`struct tegra_nand_controller`) and per-chip cached register configuration (`struct tegra_nand_chip`), including ECC OOB region metadata.
- Page I/O centers on `tegra_nand_page_xfer`, which sets command/address registers, maps main/OOB buffers for DMA, launches controller and DMA engines separately, and waits on two completions; raw page/OOB helpers reuse this path.
- ECC configuration is selected in `tegra_nand_attach_chip`: fixed 512-byte steps, algorithm defaults by page size (RS for small, BCH for large), strength is derived from controller-supported tables and OOB budget, then `config_ecc`/`bch_config` are built for hardware execution.
- Read correction is controller-specific rather than generic software ECC: `tegra_nand_read_page_hwecc` interprets `DEC_STAT_BUF`, distinguishes correctable vs uncorrectable sector flags, and falls back to erased-page checks only when all sectors fail.
- Risks: only one NAND chip/die is supported, exec-op coverage is limited to small PIO-style ops while full-page transfers bypass exec-op, ECC statistics are approximate for corrected sectors, and timeout recovery relies on explicit controller abort/reset logic.

## `sources/bpf-next/drivers/mtd/nand/raw/txx9ndfmc.c`
Platform-data-driven TXx9 NAND controller driver supporting multiple chip selects and simple on-host Hamming ECC.

- Driver-wide state (`struct txx9ndfmc_drvdata`) holds the shared MMIO base, hold/strobe timing values, controller object, and up to four registered MTDs; each chip gets `struct txx9ndfmc_priv` with CS and MTD name.
- Hardware access is classic legacy NAND: `cmd_ctrl`, `read_byte`, `read_buf`, `write_buf`, `dev_ready`; register addressing depends on `platform_data->shift`, and chip-select routing is embedded in `TXX9_NDFMCR_CS()`.
- ECC support is attached only for `NAND_ECC_ENGINE_TYPE_ON_HOST`; it resets/enables the controller ECC engine, reads ECC bytes from the data register, and corrects data using repeated `rawnand_sw_hamming_correct` over 256-byte slices.
- Probe is heavily platform-data dependent: bus clock, hold/SPW timings, flag bits (`DUMMYWRITE`, `USE_BSPRT`, `NO_RSTR`, `HOLDADD`), `ch_mask`, and `wide_mask` all shape initialization.
- Risks: older manual allocation/registration style, sparse error handling during multi-chip setup, no DT path in this file, and ECC scheme is fixed/weak compared with newer controllers.

## `sources/bpf-next/drivers/mtd/nand/raw/vf610_nfc.c`
Freescale VF610/MPC5125-style NAND controller driver using internal SRAM buffers, exec-op for generic transactions, and page-level hardware ECC for specific 2K-page configurations.

- The controller exposes a sequenced command engine (`vf610_nfc_cmd`, `vf610_nfc_run`, `vf610_nfc_done`) driven by an op parser; data moves through internal SRAM windows (`NFC_MAIN_AREA`) instead of external DMA.
- Endianness handling is explicit and nuanced: SRAM stores big-endian words, so `vf610_nfc_rd_from_sram`/`vf610_nfc_wr_to_sram` optionally byte-swap depending on access style, with `data_access` used to suppress swapping for historical full-page paths.
- Hardware ECC support is narrow: `vf610_nfc_attach_chip` only accepts on-host ECC for 2K-page devices with large enough OOB, requires ECC step size equal to page size, truncates OOB to 64 bytes, and supports only 24-bit (`ECC_45_BYTE`) or 32-bit (`ECC_60_BYTE`) correction modes.
- Page read/write helpers (`vf610_nfc_read_page`, `vf610_nfc_write_page`) run full-page transfers through SRAM, then inspect ECC status stored back into SRAM (`ECC_SRAM_ADDR`) and use erased-page checks when the controller reports failure on likely-empty data.
- Risks: strong hardware assumptions (single 2K step, one chip, fixed SRAM limits, no DMA/pipeline use), nontrivial endian behavior that is easy to misread, and ECC/OOB handling is tailored to a very specific controller contract rather than generic NAND layouts.
