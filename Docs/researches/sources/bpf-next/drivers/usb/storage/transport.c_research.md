# Research: sources/bpf-next/drivers/usb/storage/transport.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/transport.c`
- Purpose: core USB mass-storage transport engine for control, bulk, interrupt, scatter-gather, auto-sense, reset, and protocol-specific CB/CBI/Bulk-Only command execution.
- Important symbols: `usb_stor_msg_common()`, `interpret_urb_result()`, `usb_stor_invoke_transport()`, `usb_stor_CB_transport()`, `usb_stor_Bulk_transport()`, `usb_stor_stop_transport()`, reset helpers, and `last_sector_hacks()`.
- Dependencies: tightly coupled to `struct us_data` state in `usb.h`, SCSI helpers from `scsiglue.h`/`scsi_*`, protocol constants from `transport.h`/`protocol.h`, and USB core URB / SG APIs.
- Integration role: this is the execution path selected by `usb.c` via `us->transport` and `us->transport_reset`; exported helpers are shared across usb-storage subdrivers.
- Risks: concurrency is subtle and central. `US_FLIDX_ABORTING`, `URB_ACTIVE`, `SG_ACTIVE`, `TIMED_OUT`, and disconnect/reset bits coordinate abort-safe URB lifecycle; mistakes here can deadlock kernel I/O or double-unlink URBs.
- Risks: Bulk-Only handling is quirk-heavy: learned CSW signature, optional tag ignore, fake sense on babble, skipped-data-phase detection, residue heuristics, slow-device delays, and device-specific stall clearing all affect correctness.
- Risks: `usb_stor_invoke_transport()` mixes transport result handling, auto-sense retries, SAT capability detection, READ(10) retry quirks, underflow enforcement, and reset escalation; it is the main place where SCSI-visible outcomes are synthesized.
- Study notes: `last_sector_hacks()` is a focused compatibility shim for devices overstating capacity; auto-sense logic explicitly downgrades from large to 18-byte sense when “sane sense” support proves unreliable.
