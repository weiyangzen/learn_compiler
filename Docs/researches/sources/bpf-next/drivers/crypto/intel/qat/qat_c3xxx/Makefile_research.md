# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/Makefile

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/Makefile`
Build file for c3xxx PF support. Links `adf_drv.o` and `adf_c3xxx_hw_data.o` into `qat_c3xxx.o` when enabled. This reflects the older gen2-style split between PCI probe and hw description.
