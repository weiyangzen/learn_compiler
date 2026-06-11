# Research: sources/bpf-next/drivers/pci/controller/pcie-iproc-bcma.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-iproc-bcma.c`
- Purpose: BCMA glue driver that instantiates the common iProc PCIe host logic on Broadcom BCMA-discovered devices.
- Important symbols: `bcma_pcie2_fixup_class()` is an early PCI fixup forcing the class code for specific Broadcom device IDs; `iproc_bcma_pcie_map_irq()` routes legacy INTx through `bcma_core_irq(bdev, 5)`.
- Bring-up: `iproc_bcma_pcie_probe()` allocates a host bridge/private `iproc_pcie`, points it at BCMA MMIO and physical base addresses, creates one fixed 128MB MEM window from `bdev->addr_s[0]`, requests bus resources, installs the IRQ mapper, and delegates everything else to `iproc_pcie_setup()`.
- Integration: this file is intentionally thin; all link, config-space, MSI, and teardown logic lives in the shared iProc core (`pcie-iproc.c`) and header.
- Risks/study notes: the BCMA path hard-codes a single MEM aperture and one IRQ mapping scheme, so platform variation must be handled by the BCMA fabric description rather than here.
