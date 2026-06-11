# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/Makefile

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/Makefile`
Purpose: build rule for the QAT 420xx device driver.

Important symbols/configuration:
- `qat_420xx-y := adf_drv.o adf_420xx_hw_data.o`

Dependencies:
- Enabled by `CONFIG_CRYPTO_DEV_QAT_420XX`.

Integration role:
- Combines generic driver glue (`adf_drv.o`) with the 420xx hardware-description file in this prompt.

Risks:
- None visible in this file.

Study notes:
- The hardware-data file is the device-specific configuration source in this subset.
