# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_synquacer.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_synquacer.c`
Purpose: Socionext SynQuacer MMIO TIS frontend with byte-wise ordered access constraints. Important symbols: `struct tpm_tis_synquacer_phy`, custom read/write byte functions, especially 32-bit writes decomposed into descending byte stores, and platform probe/remove wiring into `tpm_tis_core`. Dependencies/integration: a thin bus-specific wrapper around `tpm_tis_core` for hardware whose MMIO window cannot tolerate normal 16/32-bit access patterns. Risks/study notes: no IRQ support is exposed (`irq = -1`); access-order comments indicate hardware-level fragility.
