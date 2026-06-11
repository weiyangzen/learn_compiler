# Research: sources/bpf-next/arch/s390/pci/pci_irq.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_irq.c`
Implements zPCI MSI delivery, including floating and CPU-directed adapter-interrupt modes, plus the per-bus parent MSI domain. Important symbols are registration helpers `zpci_set_irq()/zpci_clear_irq()`, interrupt handlers (`zpci_floating_irq_handler`, `zpci_directed_irq_handler`, fallback/remote paths), MSI domain ops (`zpci_msi_prepare`, `zpci_msi_domain_alloc/free`, `zpci_msi_teardown`), and parent-domain creation/removal; dependencies include s390 AIRQ/SIC APIs, MSI core/lib helpers, per-CPU support, and zPCI instruction wrappers. Integration role is the interrupt dataplane for all zPCI devices; risks are complex bit-vector bookkeeping, directed/fallback mode divergence, and correct teardown after partial allocation failures. Study note: the encoded parent `hwirq` is `(devfn << 16) | msi_index`.
