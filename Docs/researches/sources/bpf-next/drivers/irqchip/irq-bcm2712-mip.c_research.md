# Research: sources/bpf-next/drivers/irqchip/irq-bcm2712-mip.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-bcm2712-mip.c`
- Purpose: Broadcom BCM2712 MIP MSI-X interrupt controller driver that sits between devices and a parent interrupt domain, allocating MSI hwirqs from a bitmap and forwarding them to the parent GIC domain.
- Important symbols: `struct mip_priv` stores MMIO base, MSI address/data parameters, bitmap allocator state, parent domain, and DT-derived `msi_base`, `num_msis`, `msi_offset`.
- MSI flow: `mip_middle_domain_alloc()` reserves a power-of-two-aligned region via `bitmap_find_free_region()`, allocates parent IRQs with an `irq_fwspec`, forces parent trigger type to rising edge, then attaches `mip_middle_irq_chip` and MSI message composition.
- DT/config: `mip_parse_dt()` reads optional `brcm,msi-offset`, parses `msi-ranges` for parent SPI base and count, and reads the second `reg` entry as the MSI target address used in `mip_compose_msi_msg()`.
- Integration: `msi_create_parent_irq_domain()` creates the MSI parent domain with `mip_msi_parent_ops`; `mip_init_domains()` also programs host/VPU mask/config registers to leave host MSIs unmasked and edge-triggered.
- Risks/study notes: allocator assumes `nr_irqs` is compatible with `ilog2(nr_irqs)` region semantics; cleanup is manual and local only; correctness depends heavily on DT `msi-ranges` layout and a valid parent irqdomain.
