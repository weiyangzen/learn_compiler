# Research: sources/bpf-next/drivers/pci/controller/pcie-iproc-msi.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-iproc-msi.c`
- Purpose: Internal MSI implementation for iProc PCIe controllers that use event queues and chained GIC IRQs instead of a built-in external MSI controller.
- Important symbols: `struct iproc_msi` owns register tables, vector bitmap, DMA-backed event queues, IRQ groups, and MSI address programming; `struct iproc_msi_grp` binds one GIC IRQ to one event queue.
- Allocation model: `iproc_msi_irq_domain_alloc/free()` manage a parent MSI domain backed by a bitmap. On SMP, vectors are allocated in CPU-grouped blocks so `iproc_msi_irq_set_affinity()` can retarget by rewriting `data->hwirq` to a CPU-specific sibling.
- Event processing: `iproc_msi_handler()` drains queue head/tail pointers, decodes each queue entry back to a canonical hwirq via `decode_msi_hwirq()`, and dispatches into the MSI domain.
- Hardware programming: `iproc_msi_enable()` programs event queue DMA pages and MSI write pages, then enables each queue; some platforms also require explicit bits in `IPROC_MSI_INTS_EN`.
- Integration: `iproc_msi_init()` is called by the common iProc core after DT MSI discovery. It validates the controller type, IRQ count, and CPU divisibility assumptions, allocates coherent memory, builds the MSI domain, binds chained handlers, and enables the block. `iproc_msi_exit()` reverses that.
- Risks/study notes: affinity support assumes the number of MSI host IRQs is at least the number of CPUs and is divisible by it after truncation. Multi-MSI allocations are rejected on SMP (`nr_cpus > 1 && nr_irqs > 1`). The file mutates the global `iproc_msi_parent_ops.supported_flags` when only one CPU exists, so behavior is not strictly instance-local.
