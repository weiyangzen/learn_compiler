# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_drv.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_drv.c`
- Purpose: PCI driver for the DH895xCC VF device.
- Important symbols: `adf_probe()` allocates a VF `adf_accel_dev`, resolves the PF via `pdev->physfn`, initializes VF hardware data, enables PCI/DMA/BARs, initializes `vf.msg_received`, and calls `adf_dev_up(accel_dev, false)`; `adf_remove()` flushes VF work, tears down, and frees.
- Dependencies: PCI core, ADF device manager/config/debugfs, VF PF/VF messaging support, and VF hardware-data setup.
- Integration role: brings a VF into the generic QAT stack while linking it to its PF-owned management path.
- Risks: teardown depends on PF linkage via `physfn`; probe/cleanup paths are similar to PF but with extra PF/VF coordination, which increases failure-mode complexity.
- Study notes: unlike the PF driver, this one has no shutdown/error-handler/SR-IOV callbacks in the visible code.
