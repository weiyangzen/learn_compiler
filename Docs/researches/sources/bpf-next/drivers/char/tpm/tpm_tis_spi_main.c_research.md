# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_spi_main.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_spi_main.c`
Purpose: generic native SPI TIS driver, including full-duplex and half-duplex controller paths plus optional Cr50 specialization dispatch. Important symbols: `tpm_tis_spi_transfer_half()/full()`, standard SPI flow control, `tpm_tis_spi_init()`, `tpm_tis_spi_driver_probe()` selecting either generic or Cr50 probe, and SPI/OF/ACPI match tables. Dependencies/integration: provides the SPI `tpm_tis_phy_ops` used by `tpm_tis_core`; controller capability flags influence transfer framing and use of `SPI_TPM_HW_FLOW`. Risks/study notes: SPI wait-state handling is transport-critical; Cr50 selection happens via match data or device ID, so binding tables define behavior more than runtime detection.
