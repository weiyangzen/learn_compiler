# Research: sources/bpf-next/drivers/spi/spi-bcm-qspi.h

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcm-qspi.h`
- Purpose: shared definitions for the Broadcom QSPI core and its SoC wrappers.
- Important symbols: interrupt masks for BSPI/MSPI/L1 muxing, `enum { MSPI_DONE, BSPI_DONE, BSPI_ERR, MSPI_BSPI_DONE }`, `struct bcm_qspi_soc_intc` callback table, and endian-aware `bcm_qspi_readl()` / `bcm_qspi_writel()`.
- Integration role: provides the hardware/SoC interrupt abstraction used by `bcm_qspi_probe()` and the wrapper drivers, plus exported probe/remove/PM declarations.
- Dependencies: Linux MMIO helpers, platform device declarations, and `bool`/`u32` types.
- Risks: `get_qspi_mask()` is a small policy table that wrappers may rely on; unsupported `type` values silently map to `0`. The header is thin, so most behavior contracts live implicitly in the `.c` implementation.
- Study notes: the important boundary here is “common controller core vs SoC-specific interrupt fan-in logic”; wrappers mostly pass or implement a `bcm_qspi_soc_intc`.
