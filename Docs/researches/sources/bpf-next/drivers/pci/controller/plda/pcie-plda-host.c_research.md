# Research: sources/bpf-next/drivers/pci/controller/plda/pcie-plda-host.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/plda/pcie-plda-host.c`
- Purpose: reusable PLDA host-controller core providing ECAM access, MSI/INTx/event domains, chained interrupt plumbing, and outbound/inbound address-translation helpers.
- Important symbols: `plda_pcie_map_bus()` is the generic config mapper; `plda_init_interrupts()` wires the main event IRQ plus synthetic child IRQs for INTx and MSI; `plda_pcie_host_init()` is the top-level host bring-up entry used by platform drivers.
- MSI/INTx/event design: one hardware event IRQ is turned into an event domain; platform data names which event bit corresponds to INTx and MSI (`struct plda_event`). MSI uses a simple one-bit-per-vector allocator in `plda_irq_msi_domain_alloc()`, limited by `msi->num_vectors`.
- Dependencies/integration: expects `struct plda_pcie_rp` to be pre-populated with `bridge_addr`, `num_events`, `events_bitmap`, and optional host/event ops. Platform drivers may override event decoding and event IRQ chip behavior.
- Risks: MSI allocator ignores `nr_irqs` and only allocates a single vector per request, which is fine for single-MSI but looks incompatible with multi-vector allocations; `plda_pcie_host_init()` sets up outbound windows before `pci_host_probe()`, so bridge window discovery must already be valid in `bridge->windows`.
- Study notes: this file is the contract between `pcie-plda.h` and platform drivers; tracing `plda_handle_event()`, `plda_handle_intx()`, and `plda_handle_msi()` explains the interrupt layering.
