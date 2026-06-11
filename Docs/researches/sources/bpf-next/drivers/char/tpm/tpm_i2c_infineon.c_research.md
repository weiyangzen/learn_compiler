# Research: sources/bpf-next/drivers/char/tpm/tpm_i2c_infineon.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_i2c_infineon.c`
Purpose: Infineon SLB9635/9645 I2C TIS-like driver with custom transfer pacing and locality handling. Important symbols: global `tpm_dev`, low-level `iic_tpm_read()` / `iic_tpm_write_generic()`, TIS register/bit enums, `request_locality()`, `get_burstcount()`, and send/recv state machines. Dependencies/integration: standalone I2C implementation rather than reusing `tpm_tis_core`; relies on adapter bus locking and chip-specific retry/sleep rules. Risks/study notes: singleton global device prevents multi-chip use; many timing constants are protocol-critical; vendor-ID probing gates chip type and transfer mode, so bad reads can misclassify hardware.
