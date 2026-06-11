# Research: sources/bpf-next/drivers/irqchip/irq-msi-lib.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-msi-lib.c`
- Purpose: shared MSI domain helper library for selecting parent domains and initializing child MSI domain info.
- Important symbols: `msi_lib_init_dev_msi_info()`, `msi_lib_irq_domain_select()`.
- Dependencies/integration: used by multiple parent MSI providers in this subset (`pch_msi`, `gicp`, `odmi`, `sei`, etc.); manipulates `msi_domain_info`, `msi_parent_ops`, chip callbacks, and bus tokens.
- Risks: strict assumptions about bus token matching and presence of `irq_write_msi_msg`; misuse triggers `WARN_ON_ONCE` rather than graceful fallback; affinity callback is auto-added unless `MSI_FLAG_NO_AFFINITY`.
- Study notes: important infrastructure file: explains how parent MSI flags propagate downward and why many domain `select` ops in these drivers simply delegate here.
