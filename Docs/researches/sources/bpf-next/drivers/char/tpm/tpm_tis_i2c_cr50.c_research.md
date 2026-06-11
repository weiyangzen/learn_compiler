# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_i2c_cr50.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_i2c_cr50.c`
Purpose: Google Cr50/Ti50-specific I2C TPM driver with nonstandard read/write/status behavior and IRQ-driven readiness. Important symbols: `tpm_cr50_i2c_read()/write()`, locality helpers that bus-lock the adapter, four-byte status semantics, burst/status combined polling, and vendor-ID matching for Cr50/Ti50 variants. Dependencies/integration: bypasses `tpm_tis_core` and implements its own `tpm_class_ops` because Cr50’s I2C protocol differs materially from generic TIS I2C. Risks/study notes: locality helpers manually lock/unlock the I2C segment, so mismatched paths would deadlock; status/burst rules are Cr50-specific; firmware power management is exposed via a device property.
