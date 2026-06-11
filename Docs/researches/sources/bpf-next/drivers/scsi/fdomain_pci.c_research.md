# Research: sources/bpf-next/drivers/scsi/fdomain_pci.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fdomain_pci.c`
- Purpose: PCI front-end for the Future Domain 36C70/TMC-3260 path.
- Important symbols/configuration: `fdomain_pci_probe()`, `fdomain_pci_remove()`, PCI ID table with `PCI_VENDOR_ID_FD` / `PCI_DEVICE_ID_FD_36C70`, and `module_pci_driver(fdomain_pci_driver)`.
- Dependencies/integration: performs standard PCI enable/request-regions flow, uses BAR0 start/length and `pdev->irq`, then calls `fdomain_create()` with fixed SCSI ID 7. Removal mirrors that by calling `fdomain_destroy()`, releasing regions, and disabling the device.
- Risks/study notes: only BAR0 is used, and the driver explicitly rejects zero-length BAR0. There is no extra PCI-specific DMA/resource setup because the shared core is PIO-oriented.
