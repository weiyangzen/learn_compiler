# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_drv.c`
Older non-devm PF probe/remove implementation for c3xxx. It does explicit NUMA-aware `kzalloc_node()`, devmgr registration, fuse/strap reads, config creation, `pci_enable_device()`, 48-bit DMA selection, manual BAR discovery/mapping via `pci_iomap()`, state save, debugfs init, and `adf_dev_up()`. Cleanup is split between `adf_cleanup_accel()` and `adf_cleanup_pci_dev()`, with explicit `kfree()` on device structs. Dependencies are the older gen2 hw-data path and generic QAT services. Risks: many manual error paths, BAR loop stops on zero `base_addr`, and remove order matters because devmgr entries and PCI mappings are manually owned.
