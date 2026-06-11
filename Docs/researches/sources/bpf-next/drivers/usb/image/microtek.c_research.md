# Research: sources/bpf-next/drivers/usb/image/microtek.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/image/microtek.c`
Purpose: USB scanner driver that also registers as a SCSI host, translating SCSI commands into Microtek-specific bulk USB transactions.

Important symbols/configuration:
- `mts_usb_driver` is the USB-facing driver; `mts_scsi_host_template` is the SCSI-facing host adapter.
- Transfer pipeline uses one reusable URB plus `struct mts_transfer_context` callbacks:
  `mts_scsi_queuecommand()` -> `mts_command_done()` -> optional data stage (`mts_data_done()` / `mts_do_sg()`) -> `mts_get_status()` -> `mts_transfer_done()`.
- `mts_build_transfer_context()` chooses USB pipe based on a READ IMAGE signature (`mts_read_image_sig`) or the static opcode direction bitmap `mts_direction[]`.
- Abort/reset hooks: `mts_scsi_abort()` kills the URB, `mts_scsi_host_reset()` issues a USB device reset.
- Probe logic assumes exactly one bulk-out and two bulk-in endpoints.

Dependencies/integration:
- Depends on `microtek.h` for `mts_desc` and transfer-context layout.
- Integrates with USB core, SCSI midlayer (`scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`), scatter/gather helpers, and USB bulk URBs.

Risks:
- Endpoint discovery is tolerant about endpoint numbers but still assumes a 3-endpoint bulk-only design.
- Single `urb` and `can_queue = 1` keep concurrency minimal.
- Comments explicitly note untested multiple scanners and big-endian systems.
- Status handling is very compact: one-byte `scsi_status`, residuals inferred from `actual_length`.

Study notes:
- The key architectural boundary is “USB transport, SCSI semantics”: this file is mostly a finite-state URB chain around a SCSI request.
- `REQUEST_SENSE` is special-cased to receive directly into `sense_buffer`.
- Error mapping is mostly `DID_ABORT` / `DID_ERROR`; SCSI result low bits come from the returned device status byte.
