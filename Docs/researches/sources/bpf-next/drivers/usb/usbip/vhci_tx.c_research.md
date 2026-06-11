# Research: sources/bpf-next/drivers/usb/usbip/vhci_tx.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vhci_tx.c`
- Purpose: client-side transmit path that serializes local URBs and unlink requests into USB/IP PDUs for the remote exporter.
- Important symbols: `setup_cmd_submit_pdu()`, `vhci_send_cmd_submit()`, `vhci_send_cmd_unlink()`, dequeuers moving entries from tx queues into rx-waiting queues.
- Dependencies: socket sendmsg, scatter-gather helpers, iso descriptor packing from `usbip_common`.
- Integration role: TX thread consumes URBs staged by `vhci_urb_enqueue()` and emits protocol messages over the attached TCP socket.
- Risks: SG handling is asymmetric and relies on setting `URB_DMA_MAP_SG` before packing; send failures immediately escalate to connection error events; unlink requests move to `unlink_rx` and await a later reply.
- Study notes: only OUT payloads carry transfer data on submit; IN URBs send headers plus optional iso descriptors.
