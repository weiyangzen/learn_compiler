# Research: sources/bpf-next/kernel/irq/irqdomain.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/irqdomain.c`
- Purpose: core IRQ-domain implementation for mapping firmware/hardware interrupt identifiers (`fwnode`, OF/ACPI/software nodes, `hwirq`) into Linux virtual IRQs, including both legacy flat domains and hierarchical domains.
- Important symbols: global registry/state (`irq_domain_list`, `irq_domain_mutex`, `irq_default_domain`); fwnode wrapper type `struct irqchip_fwid`; creation path `__irq_domain_create()` / `__irq_domain_instantiate()`; mapping lifecycle `irq_domain_associate*()`, `irq_create_mapping_affinity()`, `irq_create_fwspec_mapping()`, `irq_dispose_mapping()`, `__irq_resolve_mapping()`.
- Configuration pivots: `CONFIG_IRQ_DOMAIN_HIERARCHY` enables parent/child `irq_data` chains, recursive alloc/free/activate/deactivate, push/pop APIs, and hierarchy trimming; `CONFIG_IRQ_DOMAIN_NOMAP` enables direct/no-revmap domains; `CONFIG_GENERIC_IRQ_DEBUGFS` exposes debugfs domain dumps; `CONFIG_SPARSE_IRQ` conditionally instantiates descriptors.
- Dependencies: uses irq descriptors/data/chips, firmware node APIs, OF/ACPI helpers, radix tree + RCU revmap storage, MSI helpers (`msi_device_domain_alloc_wired()` / `_free_wired()`), debugfs, and domain callbacks in `struct irq_domain_ops`.
- Integration role: this is the boundary between firmware descriptions and the generic IRQ core. Driver/domain-specific code plugs in via `ops->{match,select,translate,xlate,map,unmap,alloc,free,activate,deactivate}` while the file centralizes descriptor allocation, reverse mapping, and default-domain behavior.
- Risks: lifetime/ownership is subtle around domain names and allocated fwnodes; mapping updates require `domain->root->mutex` and mixed RCU/radix usage; hierarchy push/pop mutates embedded `irq_data` in place and depends on no active action; mismatch between trigger types during `irq_create_fwspec_mapping()` is handled but easy for providers to get wrong.
- Study notes: read in three layers: domain naming/registration, non-hierarchical map/unmap flow, then hierarchical allocation flow (`irq_domain_alloc_irqs_locked()` through `irq_domain_insert_irq()` and activation/deactivation).
