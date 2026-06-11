# Research: sources/bpf-next/drivers/spi/spi-tegra210-quad.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-tegra210-quad.c`
- Purpose: NVIDIA Tegra QSPI controller driver for Tegra210+ families, supporting single/dual/quad lanes, PIO/DMA, combined-sequence flash-style operations, TPM wait-poll, ACPI/DT enumeration, and runtime PM autosuspend.
- Important symbols: `struct tegra_qspi` tracks cached registers, DMA resources, transfer cursors, dummy cycles, and SoC capabilities (`struct tegra_qspi_soc_data`). High-level message dispatch chooses between `tegra_qspi_combined_seq_xfer()` and `tegra_qspi_non_combined_seq_xfer()`.
- Configuration details: packed mode applies to 8/16/32-bit transfers with length > 3; larger transfers may use DMA if available. Combined-sequence mode maps SPI message phases to dedicated command/address/dummy/data hardware registers and is validated by `tegra_qspi_validate_cmb_seq()`. Different SoCs vary in external-DMA support, TPM support, combined-sequence support, and chip-select count.
- Dependencies/integration: uses SPI core `transfer_one_message` and `setup`, threaded IRQ only, DMA engine when external DMA exists, device reset API, ACPI and DT match tables, runtime PM with autosuspend, and SPI message flags like `dummy_data` plus mode bit `SPI_TPM_HW_FLOW`.
- Risks: this is the most stateful driver in the set; correctness depends on careful `curr_xfer` lifetime, IRQ timeout fallback (`tegra_qspi_handle_timeout()`), DMA map/unmap ordering, and combined-sequence validation. Some helper macros use mismatched parameter names (`QSPI_COMMAND_VALUE_SET(X)` / `QSPI_ADDRESS_VALUE_SET(X)`), though they are not used in the visible code.
- Study notes: strong reference for modern SPI NOR style controller support in the SPI core without relying exclusively on `spi-mem`; it also demonstrates defensive timeout recovery when IRQ delivery is delayed.
