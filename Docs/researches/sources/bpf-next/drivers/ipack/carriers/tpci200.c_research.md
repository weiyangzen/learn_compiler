# Research: sources/bpf-next/drivers/ipack/carriers/tpci200.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/ipack/carriers/tpci200.c`
- Purpose: PCI carrier driver for the TEWS TPCI-200, exposing four IndustryPack slots, slot IRQ routing, slot clock/error/timeout control, and registration with the IPACK core.
- Important symbols: `tpci200_register()` / `tpci200_unregister()`, `tpci200_request_irq()` / `tpci200_free_irq()`, `tpci200_interrupt()`, `tpci200_create_device()`, `tpci200_pci_probe()` / `tpci200_pci_remove()`, and `tpci200_bus_ops`.
- Dependencies/integration: uses PCI BAR/resource management, MMIO register access defined in `tpci200.h`, registers an `ipack_bus_device`, and creates `ipack_device` children for each slot with per-space physical regions.
- Behavior notes: slot IRQ handlers are per-slot RCU-protected callbacks; PCI config-space mapping is also used to set PLX big-endian behavior for module access; the carrier publishes bus ops used later by device drivers like `ipoctal`.
- Risks/study notes: probe does not check return values from `tpci200_create_device()` per slot; IRQ registration assumes device-side interrupt vector programming is already done; multiple resource teardown paths are manual and worth tracing when auditing failures.
