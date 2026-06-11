# Research: sources/bpf-next/drivers/xen/platform-pci.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/platform-pci.c`
Purpose: HVM Xen platform PCI driver used to bootstrap event-channel callback delivery and grant-table auto-translation frames through a synthetic Xen PCI device.

Important symbols/configuration:
- `platform_mmio` allocator carves MMIO space for grant-table frames.
- `get_callback_via()` encodes either ISA IRQ or PCI INTx callback info for `xen_set_callback_via()`.
- `platform_pci_probe()` enables the device, requests BARs, optionally installs IRQ callback handling, allocates grant-table MMIO space, sets up auto-translated grant frames, and calls `gnttab_init()`.
- `platform_pci_resume()` reprograms callback routing after resume when vector callbacks are not in use.

Dependencies:
- PCI core, Xen HVM callback APIs, event upcall handler `xen_evtchn_do_upcall`, grant-table bootstrap helpers.

Integration role:
- Early HVM bootstrap glue: without it, HVM guests lacking vector callbacks would not receive evtchn upcalls or have auto-translated grant-table frames configured.

Risks:
- Probe ordering matters: BAR/resource setup, IRQ callback programming, grant-table frame reservation, and `gnttab_init()` are chained.
- Uses a simple monotonic MMIO allocator over BAR1; overrun is fatal (`BUG_ON`).
- Error unwind must free IRQ and auto-xlat frames correctly.

Study notes:
- This is initialization plumbing, not a general runtime driver.
- Read together with `grant-table.c` for the HVM auto-translation path.
