# Research: sources/bpf-next/kernel/irq/msi.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/msi.c`
- Purpose: generic MSI infrastructure for device-scoped MSI domains, MSI descriptor storage, domain creation, IRQ allocation/free, sysfs exposure, and hierarchical MSI activation/affinity handling.
- Important symbols: per-device state `struct msi_device_data`; descriptor allocation/store helpers `msi_alloc_desc()`, `msi_insert_desc()`, `msi_domain_first_desc()` / `msi_next_desc()`; domain creation `msi_create_irq_domain()`, `msi_create_parent_irq_domain()`, `msi_create_device_irq_domain()`; generic domain ops `msi_domain_alloc/free/activate/deactivate/translate`; allocation frontends `msi_domain_alloc_irqs_*()`, `msi_domain_alloc_irq_at()`, wired-MSI helpers.
- Configuration pivots: `CONFIG_SYSFS` creates `msi_irqs` files; `CONFIG_PCI_MSI_ARCH_FALLBACKS` / `CONFIG_PCI_XEN` enable bulk sysfs population helpers; behavior also varies by bus token and MSI flags in `struct msi_domain_info`.
- Dependencies: irqdomain hierarchy, generic IRQ activation, device core/devres, xarray-backed descriptor stores, PCI MSI attributes, sysfs, cpumasks, and domain-specific `msi_domain_ops` / `msi_parent_ops`.
- Integration role: central abstraction layer between device-specific MSI descriptor management and irqdomain-based interrupt provisioning. It lets parent MSI domains constrain child device domains while keeping per-device bookkeeping in one place.
- Risks: ownership/lifetime is intricate: descriptors, per-device domains, allocated named fwnodes, and copied `msi_domain_template` bundles all move together; `msi_check_reservation_mode()` and early activation are easy to misuse; PCI multi-MSI special cases affect allocation/failure semantics; visible code issue: `msi_domain_free_irqs_range()` is followed by `EXPORT_SYMBOL_GPL(msi_domain_free_irqs_all)`, which looks like an export-name mismatch in this snippet.
- Study notes: split study into four parts: descriptor store/xarray mechanics, domain creation, virq allocation path (`__msi_domain_alloc_irqs()`), and free path (`__msi_domain_free_irqs()` plus descriptor cleanup).
