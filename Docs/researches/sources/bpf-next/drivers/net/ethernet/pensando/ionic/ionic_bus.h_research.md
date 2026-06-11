# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_bus.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_bus.h`
Purpose: bus-abstraction header for device/IRQ operations.

Important symbols/configuration: IRQ vector allocation/free, driver registration, bus-info string, and doorbell page mapping APIs.

Dependencies: `struct ionic`.

Integration role: lets the rest of the driver call bus-neutral helpers, though the only provided implementation is PCI in `ionic_bus_pci.c`.

Risks: abstraction is thin; most users still know they are on PCI through fields in `struct ionic`.

Study notes: `ionic_bus_map_dbpage()`/`unmap_dbpage()` are notable because doorbell pages are mapped on demand rather than permanently.
