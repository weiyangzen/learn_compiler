# Research: sources/bpf-next/drivers/char/tpm/st33zp24/Makefile

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/st33zp24/Makefile`
- Builds the ST33ZP24 family as three modules: core `tpm_st33zp24.o`, I2C frontend `tpm_st33zp24_i2c.o`, and SPI frontend `tpm_st33zp24_spi.o`.
- `st33zp24.o` contains shared TPM protocol logic and PM callbacks; `i2c.o` and `spi.o` provide physical transport ops.
- Integration role: mirrors the ST33 Kconfig split and keeps bus-specific code out of the common TPM core objects.
- Study note: transport modules depend on exported symbols from `st33zp24.c`.
