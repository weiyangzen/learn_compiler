# Research: sources/bpf-next/drivers/usb/usbip/vhci_rx.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vhci_rx.c`
- Purpose: client-side receive path for USB/IP replies from the remote exporter.
- Important symbols: `pickup_urb_and_free_priv()` removes an in-flight URB by seqnum; `vhci_recv_ret_submit()` unpacks payload/iso data and gives URBs back to USB core; `vhci_recv_ret_unlink()` completes local unlink requests.
- Dependencies: `usbip_common` unpack/receive helpers, VHCI pending-queue structures.
- Integration role: RX thread is the point where remote completion becomes local URB completion on the virtual HCD.
- Risks: missing seqnums are treated as protocol errors and tear down the connection; unlink races are expected and logged rather than fatal; received data paths must clear `URB_DMA_MAP_SG` after SG payload reconstruction.
- Study notes: `vhci_priv_tx_empty()` suppresses timeout escalation on idle connections by allowing `-EAGAIN` receives when no URBs are pending.
