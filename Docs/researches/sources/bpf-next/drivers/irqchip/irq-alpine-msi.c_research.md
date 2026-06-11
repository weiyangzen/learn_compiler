# Research: sources/bpf-next/drivers/irqchip/irq-alpine-msi.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-alpine-msi.c`
- Purpose: MSI/MSI-X parent domain for Annapurna Labs Alpine platforms, translating MSI allocations into GIC SPIs via a middle IRQ domain.
- Important symbols: `struct alpine_msix_data`, bitmap allocators `alpine_msix_allocate_sgi()` / `free_sgi()`, `alpine_msix_compose_msi_msg()`, middle-domain alloc/free ops, `alpine_msix_init_domains()`.
- Dependencies/integration: depends on GIC irqdomain parenting, generic MSI library/domain helpers, DT properties `al,msi-base-spi` and `al,msi-num-spis`, and PCI MSI support.
- Behavior notes: MSI message address is synthesized from a base resource with cluster-target bits plus `(hwirq << 3)`; allocation reserves contiguous SPI ranges in a bitmap.
- Risks/study notes: naming uses “sgi” in helpers but the resource is actually GIC interrupt space described by `spi_first/num_spis`; parent GIC IRQ type is forced to rising edge after allocation.
