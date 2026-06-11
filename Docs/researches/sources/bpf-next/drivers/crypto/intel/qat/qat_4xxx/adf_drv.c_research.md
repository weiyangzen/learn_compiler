# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_drv.c`
PCI PF driver for 4xxx/401xx/402xx devices. Flow mirrors 420xx: allocate device state, register with devmgr, call `adf_init_hw_data_4xxx(ent->device)`, read fuse/revision data, build config, enable PCI/DMA, run gen4 config init, map BARs, save PCI state, then start via `adf_dev_up()` and `adf_sysfs_init()`. Dependencies are generic QAT PF infrastructure plus 4xxx-specific hw-data setup. Risk/study note: this older-style driver manually unwinds failures instead of using devm actions, so cleanup ordering matters.
