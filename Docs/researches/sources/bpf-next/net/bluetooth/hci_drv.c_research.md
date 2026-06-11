# Research: sources/bpf-next/net/bluetooth/hci_drv.c

Source group: `group-004031-b2fce453845f`
Grouped report: `Docs/researches/groups/group-004031-b2fce453845f_research.md`

## `sources/bpf-next/net/bluetooth/hci_drv.c`
- Purpose: implements a driver-specific HCI command/event subprotocol carried as `HCI_DRV_PKT`, with helpers to synthesize command-status/command-complete responses back into the normal HCI receive path.
- Important symbols: `hci_drv_cmd_status` and `hci_drv_cmd_complete` build custom driver events with `struct hci_drv_ev_hdr`; `hci_drv_process_cmd` parses `struct hci_drv_cmd_hdr`, validates payload length, resolves OGF/OCF, and dispatches into `hdev->hci_drv->{common,specific}_handlers`.
- Dependencies: `hci_core.h` for `hci_recv_frame`, `hci_drv.h` for the driver packet ABI, and the `hdev->hci_drv` handler tables supplied by the transport/driver side.
- Integration role: `hci_core.c` intercepts `HCI_DRV_PKT` in `hci_send_frame` and routes it here instead of sending it to hardware. That makes this file the in-kernel control-plane dispatch for driver-private commands while still reporting results through the same receive/event machinery as ordinary HCI traffic.
- Risks: dispatch semantics are strict. Length must exactly match `handler->data_len`, missing tables return synthetic “unknown command”, and indexing differs between common handlers and OGF `HCI_DRV_OGF_DRIVER_SPECIFIC` handlers. Anyone populating handler arrays must match those indexing rules exactly.
- Study notes: the response path is intentionally looped back through `hci_recv_frame`, so driver-private completions are observable by the same upper-layer infrastructure that consumes ordinary HCI packets.
