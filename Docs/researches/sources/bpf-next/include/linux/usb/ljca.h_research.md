# Research: sources/bpf-next/include/linux/usb/ljca.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/ljca.h`
- Purpose: API surface for Intel LJCA USB adapter subclients exposed via the auxiliary bus.
- Important symbols: `struct ljca_client`, event callback typedef `ljca_event_cb_t`, info structs for GPIO/I2C/SPI subdevices, and transfer/event registration APIs.
- Dependencies/integration: sits between a parent LJCA adapter driver and per-function auxiliary drivers; uses `auxiliary_device`, lists, spinlocks, and bitmap helpers.
- Risks/study notes: event callbacks run in interrupt context and event payload lifetime ends at callback return; `ljca_transfer()` length semantics are asymmetric and callers must size `ibuf` correctly.
