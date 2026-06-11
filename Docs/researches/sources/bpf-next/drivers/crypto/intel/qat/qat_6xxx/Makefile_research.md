# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/Makefile

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/Makefile`
Build glue for gen6 PF support. `qat_6xxx.o` is composed from `adf_drv.o` and `adf_6xxx_hw_data.o` under `CONFIG_CRYPTO_DEV_QAT_6XXX`. This isolates new-gen PCI logic from older PF modules.
