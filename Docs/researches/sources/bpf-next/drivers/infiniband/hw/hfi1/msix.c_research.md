# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/msix.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/msix.c`
- Purpose: allocates MSI-X vectors, requests IRQs for general/SDMA/receive-context/netdev paths, programs interrupt remapping, and tears everything down.
- Important symbols:
  - `msix_initialize()` computes total vector count as `1 + num_sdma + n_krcv_queues + num_netdev_contexts`, allocates PCI IRQ vectors, and sets up the tracking bitmap/table.
  - `msix_request_irq()` is the common allocator: picks a free vector, requests the PCI IRQ, stores metadata, and applies affinity via `hfi1_get_irq_affinity()`.
  - `msix_request_general_irq()`, `msix_request_sdma_irq()`, `msix_request_rcd_irq()`, and `msix_netdev_request_rcd_irq()` are typed wrappers.
  - `enable_sdma_srcs()` turns on per-engine interrupt sources after vector assignment.
  - `msix_free_irq()` and `msix_clean_up_interrupts()` release IRQs and vectors.
  - `msix_netdev_synchronize_irq()` synchronizes netdev RX IRQs before shutdown/disable.
- Dependencies: PCI MSI-X APIs, interrupt handlers from elsewhere (`general_interrupt`, `sdma_interrupt`, `receive_context_interrupt*`), affinity helpers, SDMA/netdev context accessors, and device-specific remap helpers.
- Integration role: central IRQ-resource manager for the HFI1 device. Netdev and SDMA setup code assume these helpers perform vector allocation and hardware mapping.
- Risks:
  - `msix_request_irq()` returns `-EINVAL` for invalid `type` after already marking a bitmap bit; current callers appear to pass valid types, but the function itself does not roll back in that path.
  - Initialization hard-fails if total vectors reach/exceed `CCE_NUM_MSIX_VECTORS`.
  - Cleanup ordering matters: free IRQ handlers before freeing vectors.
- Study notes: general IRQ is required to be vector 0; that invariant is checked explicitly.
