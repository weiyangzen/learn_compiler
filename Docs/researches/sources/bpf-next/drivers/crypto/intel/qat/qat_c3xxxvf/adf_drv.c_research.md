# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_drv.c`
Older VF PCI driver. It allocates a VF `adf_accel_dev`, links it to the PF via `pdev->physfn` in devmgr, initializes fixed VF hw data, creates config, enables PCI and 48-bit DMA, maps BARs manually, initializes VF2PF completion state, starts debugfs, then calls `adf_dev_up(accel_dev, false)`. Dependencies include VF workqueue cleanup (`adf_flush_vf_wq`) and PF association from the device manager. Risks: assumes PF is already present; no explicit shutdown handler; lifetime is fully manual.
