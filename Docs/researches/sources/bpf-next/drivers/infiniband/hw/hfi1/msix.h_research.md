# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/msix.h

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/msix.h`
- Purpose: declarations for MSI-X setup/teardown and netdev-specific IRQ helpers.
- Important symbols: `msix_initialize()`, `msix_request_irqs()`, `msix_clean_up_interrupts()`, per-resource request helpers, `msix_free_irq()`, `msix_netdev_synchronize_irq()`, and `msix_netdev_request_rcd_irq()`.
- Dependencies: `hfi.h`.
- Integration role: small interface layer used by core device init and netdev receive-context setup.
- Risks: none in the header itself; correctness depends on the lifetime rules in `msix.c`.
- Study notes: separation between generic device IRQ allocation and netdev receive-context IRQ requests is intentional.
