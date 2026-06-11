# Research: sources/bpf-next/drivers/base/platform-msi.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/platform-msi.c`
- Purpose: helper layer for platform-device MSI setup using the generic MSI domain framework.
- Important symbols/config: `platform_device_msi_init_and_alloc_irqs()`, `platform_device_msi_free_irqs_all()`, `platform_msi_template`, and the temporary `platform_msi_write_msi_msg()` indirection via `chip_data`.
- Dependencies/integration: requires a parent MSI domain in `dev->msi.domain`; creates a child device MSI domain with `msi_create_device_irq_domain()` and allocates vectors via `msi_domain_alloc_irqs_range()`.
- Risks: relies on storing `irq_write_msi_msg_t` callback in domain/chip data as a migration shim; that coupling is easy to break if irq-chip expectations change. Input validation is minimal: no parent domain or callback means `-EINVAL`.
- Study notes: read with generic MSI domain internals; the important idea is that platform devices get a per-device MSI domain layered on an existing parent.
