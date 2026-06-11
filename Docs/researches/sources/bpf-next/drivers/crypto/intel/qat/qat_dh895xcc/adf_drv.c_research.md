# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_drv.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_drv.c`
- Purpose: PCI driver for the DH895xCC PF device.
- Important symbols: `adf_probe()` allocates `adf_accel_dev`, initializes hardware data, validates fuse-derived masks, creates config state, enables PCI/DMA/BARs, and calls `adf_dev_up(accel_dev, true)`; `adf_remove()`/`adf_shutdown()` drive teardown.
- Dependencies: PCI core, ADF device manager/config/debugfs/core lifecycle, DH895xCC hardware-data setup, and firmware names from the header.
- Integration role: entry point that binds the PF hardware into the generic QAT stack and triggers higher-level service initialization.
- Risks: cleanup paths are deep and stateful, so error unwinding is easy to break; probe rejects devices on memoryless NUMA nodes when the system has multiple nodes; only the DH895XCC PCI ID is accepted.
- Study notes: `MODULE_FIRMWARE()` advertises both AE and MMP firmware blobs, and `request_module("intel_qat")` suggests a dependency on the common module.
