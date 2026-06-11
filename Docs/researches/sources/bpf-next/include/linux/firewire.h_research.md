# Research: sources/bpf-next/include/linux/firewire.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firewire.h`
- Purpose: primary internal FireWire/IEEE-1394 core API, covering CSR parsing, card/device/unit objects, async transactions, address handlers, descriptors, isochronous streaming, and bus-management support.
- Important symbols: CSR offsets/keys, `struct fw_card`, `struct fw_device`, `struct fw_unit`, `struct fw_packet`, `struct fw_transaction`, `struct fw_address_handler`, `struct fw_iso_context`, plus helpers like `fw_send_request()`, `fw_core_add_address_handler()`, `fw_iso_context_*()`.
- Dependencies/integration: deep coupling with device model, DMA, workqueues, timers, kref, sysfs, bus reset handling, and controller-driver callbacks. This is the public internal contract between `firewire-core` and FireWire drivers.
- Risks/study notes: several comments encode hard ordering guarantees, especially generation vs. node ID visibility across bus resets. Callback context varies: some transaction callbacks can run immediately in caller context for local-node or prequeue errors. Isochronous paths mix DMA buffers and workqueue-driven completion processing.
