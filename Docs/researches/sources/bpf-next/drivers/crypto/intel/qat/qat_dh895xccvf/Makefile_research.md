# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/Makefile

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/Makefile`
- Purpose: build glue for the DH895xCC VF driver.
- Important configuration: `CONFIG_CRYPTO_DEV_QAT_DH895xCCVF` builds `qat_dh895xccvf.o` from `adf_drv.o` and `adf_dh895xccvf_hw_data.o`.
- Integration role: packages VF-specific PCI probe logic plus VF hardware-data definitions.
