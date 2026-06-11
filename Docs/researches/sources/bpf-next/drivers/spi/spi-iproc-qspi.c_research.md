# Research: sources/bpf-next/drivers/spi/spi-iproc-qspi.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-iproc-qspi.c`
- Purpose: Broadcom iProc/Northstar2 QSPI interrupt-controller wrapper around the shared Broadcom QSPI core.
- Important symbols/config: `struct bcm_iproc_intc` implements `bcm_qspi_soc_intc` callbacks over SoC-specific interrupt registers. `bcm_iproc_qspi_get_l2_int_status()` maps per-bit status registers to core `MSPI_DONE`/`BSPI_DONE`/`BSPI_ERR`; `bcm_iproc_qspi_int_ack()` and `_int_set()` ack/mask them with optional big-endian MMIO handling.
- Dependencies/integration: depends entirely on `spi-bcm-qspi.h` / `bcm_qspi_probe()` and only supplies SoC-level interrupt plumbing plus DT matches.
- Risks: interrupt mapping is indirect and depends on `get_qspi_mask(type)` semantics from the unseen shared core; only 7 interrupt slots are scanned.
- Study notes: useful to understand how Broadcom splits common QSPI engine logic from per-SoC interrupt register layout.
