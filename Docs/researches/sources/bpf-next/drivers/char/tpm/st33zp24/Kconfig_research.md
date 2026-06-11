# Research: sources/bpf-next/drivers/char/tpm/st33zp24/Kconfig

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/st33zp24/Kconfig`
- Defines STMicroelectronics ST33ZP24 TPM1.2 core config plus separate I2C and SPI transport options.
- `TCG_TIS_ST33ZP24` is a hidden core tristate selected by bus-specific configs; both bus drivers depend only on their transport subsystem and select the core.
- Integration role: this sub-Kconfig is included from the parent TPM Kconfig and controls objects in `st33zp24/Makefile`.
- Study note: unlike generic TIS, this family has its own core/transport stack rather than selecting `TCG_TIS_CORE`.
