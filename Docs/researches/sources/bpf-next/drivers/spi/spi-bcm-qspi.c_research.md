# Research: sources/bpf-next/drivers/spi/spi-bcm-qspi.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcm-qspi.c`
- Purpose: common Broadcom QSPI driver supporting two hardware paths: MSPI for generic command transfers and BSPI for accelerated flash reads. It is intended for reuse by SoC wrapper drivers.
- Key symbols: `struct bcm_qspi` carries controller state, MSPI/BSPI mode, completions, endian mode, rev info, and current transfer positions. `bcm_qspi_exec_mem_op()` selects BSPI vs MSPI for `spi-mem` reads. `bcm_qspi_transfer_one()` handles standard SPI transfers through MSPI. `bcm_qspi_probe()` sets resources, IRQs, clocking, and registers the controller.
- BSPI path: `bcm_qspi_bspi_set_mode()` configures flex or strap-override mode for single/dual/quad reads; `bcm_qspi_bspi_exec_mem_op()` breaks reads into `BSPI_READ_LENGTH` chunks and completes them via RAF interrupts; alignment and boundary checks force fallbacks to MSPI.
- MSPI path: `write_to_hw()` fills TXRAM/CDRAM slots, `read_from_hw()` drains RXRAM with 8/16/32/64-bit handling, and `update_qspi_trans_byte_count()` decides when to stop, deselect, or delay. Clock programming is centralized in `bcm_qspi_hw_set_parms()`.
- Dependencies/integration: SPI core, `spi-mem`, DT-compatible matching data, optional SoC interrupt-controller callbacks from `spi-bcm-qspi.h`, optional separate chip-select register, optional big-endian MMIO.
- Risks: suspend/resume ordering is suspicious because `bcm_qspi_resume()` calls `bcm_qspi_hw_init()` before `clk_prepare_enable()`. The `spi-mem` implementation only supports read-like ops with address/data-in; unsupported ops return `-EOPNOTSUPP`. Control flow is highly split between BSPI/MSPI, making feature parity and bug reproduction path-dependent.
- Study notes: this file is effectively a shared core, with SoC wrappers mainly supplying compatible matching and optional interrupt-controller plumbing. BSPI is optimized for flash reads, not as a general replacement for MSPI.
