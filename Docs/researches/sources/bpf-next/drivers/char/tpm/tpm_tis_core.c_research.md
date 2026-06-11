# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_core.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_core.c`
Purpose: core TPM TIS transport engine shared across MMIO, SPI, I2C, and platform variants. Important symbols: locality management, IRQ setup/teardown, `wait_for_tpm_stat()`, burst-count send/recv state machines, retry/CRC hooks, timeout/duration vendor overrides, iTPM probing, and exported init/remove/resume APIs. Dependencies/integration: consumes abstract `tpm_tis_phy_ops`, owns `tpm_class_ops tpm_tis`, integrates with TPM core startup/bootstrap/timeouts, and optionally manipulates Intel LPC `CLKRUN#`. Risks/study notes: this is the main correctness hotspot; concurrency around locality reference counting, IRQ fallback, and cancellation semantics matters; several vendor quirks are encoded here rather than in per-device drivers.
