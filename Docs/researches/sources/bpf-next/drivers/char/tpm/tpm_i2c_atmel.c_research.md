# Research: sources/bpf-next/drivers/char/tpm/tpm_i2c_atmel.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_i2c_atmel.c`
Purpose: Atmel AT97SC3204T-specific I2C TPM driver using raw TPM frames rather than TIS-style locality/status registers. Important symbols: `struct priv_data` buffering early reads, `i2c_atmel_send()`, `i2c_atmel_read_status()` doing full-response prefetch, and `i2c_atmel_recv()` using cached header length. Dependencies/integration: plugs into `tpm_class_ops` with auto-startup, minimal cancel/status semantics, and standard I2C probe/remove/PM registration. Risks/study notes: no explicit device detection beyond startup success; cached header assumes first read contains a valid `tpm_header`; incomplete sends are treated as fatal because upper layers cannot recover.
