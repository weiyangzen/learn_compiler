# Research: sources/bpf-next/drivers/usb/storage/protocol.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/protocol.c`
- Purpose: common protocol helpers for usb-storage, covering command shaping (`pad12`, `ufi`, transparent SCSI) and transfer-buffer access across scatterlists.
- Important symbols/config: `usb_stor_pad12_command()` and `usb_stor_ufi_command()` normalize command size to 12 bytes; UFI path also fixes transfer lengths for `INQUIRY`, `MODE_SENSE_10`, and `REQUEST_SENSE`; `usb_stor_access_xfer_buf()` is the core SG walker used by many quirk drivers.
- Dependencies/integration: all helpers dispatch through `usb_stor_invoke_transport()` from the transport layer; SG access relies on `sg_mapping_iter`, `scsi_sglist()`, and `scsi_set_resid()`.
- Risks/study notes: callers rely on `usb_stor_access_xfer_buf()` to maintain `sgptr`/`offset` incrementally across chunked copies; correctness depends on `srb->cmd_len` and SCSI buffer metadata already being sane.
