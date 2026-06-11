# Research: sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-msi.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-msi.c`
- Purpose: MSI domain glue for fsl-mc devices. It computes per-device MSI hwirqs, writes programmed MSI messages back into MC firmware, locates the correct MSI domain, and allocates/frees Linux IRQs through generic MSI domains.
- Important symbols: `fsl_mc_domain_calc_hwirq()`, `__fsl_mc_msi_write_msg()`, `fsl_mc_msi_create_irq_domain()`, `fsl_mc_find_msi_domain()`, `fsl_mc_msi_domain_alloc_irqs()`.
- Dependencies/integration: sits between Linux MSI/irqdomain APIs and DPRC firmware calls `dprc_set_irq()` / `dprc_set_obj_irq()`. OF path uses `of_msi_map_get_device_domain()` fallback to parent domain; ACPI path uses IORT.
- Risks/study notes: the hwirq scheme bakes readability into numbering (`icid * 10000 + msi_index`), so uniqueness depends on ICID uniqueness. `fsl_mc_msi_write_msg()` assumes the bus DPRC’s `irq_resources` array is indexed by `msi_index`; that ownership mapping is important to trace in allocator code not shown here.
