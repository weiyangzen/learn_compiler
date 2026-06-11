# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_spi.h

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_spi.h`
Purpose: SPI transport declarations and shared per-device struct for TIS-over-SPI drivers. Important symbols: `struct tpm_tis_spi_phy`, `tpm_tis_spi_init()`, `tpm_tis_spi_transfer()`, and optional Cr50 SPI probe/resume declarations behind config guards. Dependencies/integration: bridges `tpm_tis_core` and SPI frontends, including a flow-control callback and `ready` completion for IRQ/delay based pacing. Risks/study notes: SPI backends share one struct but may impose very different timing semantics, especially Cr50.
