# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_drv.c`
Manual VF PCI driver for c62x VFs. It mirrors `qat_c3xxxvf/adf_drv.c`: allocate VF device, attach to PF through devmgr, init fixed hw data, create config, enable PCI/DMA, map BARs, init VF2PF completion, debugfs, then `adf_dev_up(..., false)`. Dependencies and risks are the same as the c3xxx VF path: PF presence is assumed, teardown is manual, and no devm safety net exists.
