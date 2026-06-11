# Research: sources/bpf-next/arch/x86/include/asm/xen/pci.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/pci.h`
Purpose: config-gated Xen PCI init and MSI frontend interface declarations. Important symbols: `pci_xen_init()`, `pci_xen_hvm_init()`, `pci_xen_initial_domain()`, `struct xen_pci_frontend_ops`, `xen_pci_frontend_enable_{msi,msix}()`. Dependencies/integration: bridges generic PCI/MSI code to Xen pcifront when `CONFIG_PCI_XEN` and optionally `CONFIG_XEN_PV_DOM0`/`CONFIG_PCI_MSI` are enabled. Risks/study notes: most helpers degrade to `-ENOSYS`/`-1` stubs, so callers must tolerate absent Xen PCI frontend support.
