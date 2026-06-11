# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_bus_pci.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_bus_pci.c`
Purpose: PCI transport implementation for ionic, including probe/remove, BAR mapping, SR-IOV VF bookkeeping, error recovery, and bus-specific IRQ/dbpage helpers.

Important symbols/configuration: `ionic_id_table` matches PF/VF PCI IDs; `ionic_setup_one()` sequences PCI enable, BAR mapping, `ionic_setup()`, identify/init, CMB discovery, and port init; `ionic_probe()` allocates devlink-backed `struct ionic`, sets DMA mask, allocates/initializes a LIF, registers devlink/netdev, auxbus, watchdog, and doorbell checks; `ionic_sriov_configure()` and `ionic_vf_{alloc,dealloc}` manage VF stats DMA and SR-IOV state; reset/error hooks use `reset_prepare/reset_done` and `pci_error_detected`.

Dependencies: PCI core, devlink, auxbus, debugfs, LIF helpers, and many core driver helpers declared in unseen files.

Integration role: this is the platform entry point registered by `ionic_bus_register_driver()` and the owner of full device lifecycle under PCI.

Risks: `ionic_map_bars()` only permanently maps BAR0; later code assumes doorbells can be accessed through mapped pages or dynamic mappings, so any mismatch in unseen setup is critical. VF stats configuration ignores failures from older firmware by design, which can silently degrade observability. Recovery paths are complex and stateful (`FW_RESET`, `FW_STOPPING`, queue lock, auxbus unregister), making ordering bugs plausible.

Study notes: `ionic_clear_pci()` centralizes BAR/dev pointer teardown; follow that with `ionic_dev_teardown()` and debugfs deletion when studying failure unwinds. `CONFIG_PPC64` special-cases MSI addressability.
