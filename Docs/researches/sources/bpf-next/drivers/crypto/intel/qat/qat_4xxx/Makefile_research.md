# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/Makefile

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/Makefile`
Build glue for the 4xxx PF module. `CONFIG_CRYPTO_DEV_QAT_4XXX` produces `qat_4xxx.o` from `adf_drv.o` and `adf_4xxx_hw_data.o`. Integration role is narrow but ABI-relevant: object composition determines which hardware description and PCI probe logic ship together.
