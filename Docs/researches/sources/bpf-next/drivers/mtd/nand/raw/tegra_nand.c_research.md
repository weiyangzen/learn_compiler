# Research: sources/bpf-next/drivers/mtd/nand/raw/tegra_nand.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/tegra_nand.c`
NVIDIA Tegra NAND controller driver with exec-op parsing for simple commands and DMA-backed full-page transfers with RS or BCH hardware ECC.

- State is split between controller-wide DMA/IRQ/runtime-PM state (`struct tegra_nand_controller`) and per-chip cached register configuration (`struct tegra_nand_chip`), including ECC OOB region metadata.
- Page I/O centers on `tegra_nand_page_xfer`, which sets command/address registers, maps main/OOB buffers for DMA, launches controller and DMA engines separately, and waits on two completions; raw page/OOB helpers reuse this path.
- ECC configuration is selected in `tegra_nand_attach_chip`: fixed 512-byte steps, algorithm defaults by page size (RS for small, BCH for large), strength is derived from controller-supported tables and OOB budget, then `config_ecc`/`bch_config` are built for hardware execution.
- Read correction is controller-specific rather than generic software ECC: `tegra_nand_read_page_hwecc` interprets `DEC_STAT_BUF`, distinguishes correctable vs uncorrectable sector flags, and falls back to erased-page checks only when all sectors fail.
- Risks: only one NAND chip/die is supported, exec-op coverage is limited to small PIO-style ops while full-page transfers bypass exec-op, ECC statistics are approximate for corrected sectors, and timeout recovery relies on explicit controller abort/reset logic.
