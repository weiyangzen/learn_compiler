# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_spi_cr50.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_spi_cr50.c`
Purpose: Cr50-specific SPI PHY layer on top of the generic SPI transport, adding sleep/wake timing, ready-IRQ confirmation, and access-delay enforcement. Important symbols: `struct cr50_spi_phy`, `cr50_ensure_access_delay()`, `cr50_wake_if_needed()`, flow control override, `tpm_tis_spi_cr50_transfer()`, and firmware version reader `cr50_print_fw_version()`. Dependencies/integration: reuses `tpm_tis_spi_transfer()` and `tpm_tis_resume()` but wraps them with Cr50 timing policy and firmware-power-managed flagging. Risks/study notes: jiffies-based wake/delay heuristics are central to correctness; IRQ presence is probed heuristically and can downgrade to delay mode after several failed confirmations.
