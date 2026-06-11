# Research: sources/bpf-next/drivers/char/tpm/tpm_tis_i2c.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_tis_i2c.c`
Purpose: native TPM 2.0 I2C PTP/TIS transport implemented as a `tpm_tis_core` PHY backend. Important symbols: register remapping in `tpm_tis_i2c_address_to_register()`, guard-time handling (`tpm_tis_i2c_init_guard_time()`), retry-until-ACK transfers, sanity checks for read-zero bits, and CRC verification via `TPM_DATA_CSUM`. Dependencies/integration: uses `tpm_tis_core` for protocol/state while translating TIS register semantics to I2C-specific register layout and timing rules. Risks/study notes: guard-time rules are subtle and vendor-driven; locality is hardwired to 0; read sanity checks deliberately convert protocol violations into `-EIO`, which may surface flaky hardware.
