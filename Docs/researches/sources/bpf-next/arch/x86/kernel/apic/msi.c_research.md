# Research: sources/bpf-next/arch/x86/kernel/apic/msi.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/msi.c`
- Purpose: x86 MSI domain plumbing for PCI MSI/MSI-X and DMAR MSI, including affinity migration semantics and parent-domain integration.
- Important symbols:
  `x86_pci_msi_default_domain`;
  `msi_set_affinity()` with careful two-step retargeting for non-maskable/non-remapped MSIs;
  `x86_msi_prepare()` and `x86_init_dev_msi_info()` configure MSI allocation info and domain/chip behavior;
  `native_create_pci_msi_domain()` / `x86_create_pci_msi_domain()`;
  DMAR-specific `dmar_msi_controller`, `dmar_alloc_hwirq()`, `dmar_free_hwirq()`.
- Dependencies: IRQ/vector domain, APIC MSI message composer (`__irq_msi_compose_msg()`), IRQ remapping, DMAR/HPET/Xen hooks, PCI MSI framework.
- Integration role: connects top-level MSI domains to the x86 vector domain or remapping domains and ensures MSI messages reflect APIC destination/vector state.
- Risks/study notes: affinity updates are subtle because MSI address/data is non-atomic; code explicitly handles transient spurious interrupts and temporary local-vector redirection during migration.
