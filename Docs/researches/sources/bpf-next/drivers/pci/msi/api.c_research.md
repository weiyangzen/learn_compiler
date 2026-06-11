# Research: sources/bpf-next/drivers/pci/msi/api.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/api.c`
- Purpose: exported driver-facing MSI/MSI-X APIs: legacy enable/disable helpers, vector-count query, dynamic MSI-X allocation/free after enablement, vector allocation with affinity, IRQ lookup, affinity lookup, restore, and global enable query.
- Important symbols/config: prefers `pci_alloc_irq_vectors[_affinity]()` over legacy single-purpose APIs; INTx fallback only happens when `PCI_IRQ_INTX` is allowed and `min_vecs == 1`; dynamic MSI-X requires `MSI_FLAG_PCI_MSIX_ALLOC_DYN`.
- Dependencies/integration/risk: thin policy/wrapper layer over internal `__pci_enable_*`, MSI descriptors, and irqdomain support. Risk is API misuse: mixing managed IRQ vectors with manual free, calling dynamic alloc without MSI-X support, or relying on affinity data when none was requested.
