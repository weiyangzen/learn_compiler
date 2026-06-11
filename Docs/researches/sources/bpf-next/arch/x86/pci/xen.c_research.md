# Research: sources/bpf-next/arch/x86/pci/xen.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/xen.c`
- Purpose: Xen-specific PCI IRQ/MSI integration for PV, HVM, and initial-domain modes, including ACPI GSI registration hooks and MSI domain creation.
- Important symbols: `xen_pcifront_enable_irq()`, `xen_register_pirq()`, HVM/PV/initial-domain MSI setup paths, `xen_create_pci_msi_domain()`, `xen_setup_pci_msi()`, `pci_xen_init()`, `pci_xen_hvm_init()`, and `pci_xen_initial_domain()`.
- Dependencies/config: Xen hypercalls (`PHYSDEVOP_*`), Xen IRQ binding helpers, ACPI GSI registration overrides, MSI core, x86 init hooks, and mode checks (`xen_pv_domain`, `xen_hvm_domain`, `xen_initial_domain`).
- Integration role: replaces native PCI interrupt plumbing with Xen event-channel/pirq machinery, and under HVM can override the MSI domain init hook after APIC setup.
- Risks/study notes: behavior diverges sharply by Xen mode; the file effectively contains three PCI interrupt implementations. MSI setup also has compatibility fallback around segment-aware hypercalls and multi-MSI support.
