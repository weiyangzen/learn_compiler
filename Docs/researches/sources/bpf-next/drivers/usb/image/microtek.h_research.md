# Research: sources/bpf-next/drivers/usb/image/microtek.h

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/image/microtek.h`
Purpose: shared private definitions for the Microtek USB/SCSI driver.

Important symbols/configuration:
- `mts_scsi_cmnd_callback` abstracts the SCSI completion callback.
- `struct mts_transfer_context` carries per-command state across URB callbacks: SCSI command pointer, data pointer/length, pipe, current SG entry, and returned status byte storage.
- `struct mts_desc` is the per-device object: USB device/interface, endpoint numbers, `Scsi_Host`, one URB, and embedded transfer context.
- Endpoint constants: `MTS_EP_OUT`, `MTS_EP_RESPONSE`, `MTS_EP_IMAGE`, `MTS_EP_TOTAL`.
- `MTS_SCSI_ERR_MASK` preserves host/status bit layout when finalizing `srb->result`.

Dependencies/integration:
- Consumed by `microtek.c`; relies on SCSI and USB kernel types being available before inclusion.

Risks:
- `scsi_status` is just a `u8 *`; allocation/lifetime must stay aligned with `mts_desc`.
- Doubly-linked `next/prev` fields exist in `mts_desc` but are unused in the visible implementation.

Study notes:
- This header is thin but important: it defines the callback/state model that makes the URB chain work.
