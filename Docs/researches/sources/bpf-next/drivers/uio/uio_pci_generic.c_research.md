# Research: sources/bpf-next/drivers/uio/uio_pci_generic.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/uio/uio_pci_generic.c`
- Purpose: generic bind-by-`new_id` UIO PCI driver for devices with PCI 2.3 INTx masking support, intended for userspace drivers.
- Important symbols: `struct uio_pci_generic_dev`, `release()`, `irqhandler()`, `probe()`, `pci_check_and_mask_intx()`, `pci_intx_mask_supported()`.
- Dependencies/integration: uses managed PCI enable (`pcim_enable_device`) and managed UIO registration; enumerates PCI BAR memory resources into `info.mem[]` with page-aligned `addr`/`offs`/`size`.
- Risks/study notes: comment explicitly states DMA use is insecure; `release()` forcibly clears bus mastering on close and may wedge hardware; only dynamic IDs are supported (`id_table = NULL`), so deployment depends on sysfs bind/unbind flows.
