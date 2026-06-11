# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_irq.c

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_irq.c`
- Purpose: interrupt resource management for PF MSI-X vectors plus a separate virtual IRQ bitmap for SR-IOV VF-facing allocation.
- Important symbols: tracker initialization via `ice_init_irq_tracker()` and `ice_init_virt_irq_tracker()`, allocation/free via `ice_alloc_irq()` and `ice_free_irq()`, and VF-space allocation via `ice_virt_get_irqs()`/`ice_virt_free_irqs()`.
- Allocation model: static vectors come from `pci_alloc_irq_vectors()`. If the platform supports dynamic MSI-X growth, additional vectors are represented as `dynamic` entries and materialized via `pci_msix_alloc_irq_at()`. XArray allocation guarantees lowest available index.
- Dependencies: PCI/MSI-X core, xarray, bitmap helpers, and PF capability fields such as `num_msix_vectors`. `ice_get_default_msix_amount()` folds in RSS, FDIR, and RDMA needs.
- Integration role: central IRQ allocator used by the main netdev path and by RDMA via the exported wrappers in `ice_idc.c`.
- Risks: the division between static and dynamic entries is subtle; callers must honor the returned `msi_map.index < 0` failure contract. VF “virtual” IRQ indices are just PF-relative bookkeeping for programming registers, not full allocations.
- Study notes: `pf->msix.rest` feeds the virtual tracker base/range, so SR-IOV IRQ assignment is explicitly the tail of the PF-allowed vector space.
