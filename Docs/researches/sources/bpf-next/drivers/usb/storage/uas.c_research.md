# Research: sources/bpf-next/drivers/usb/storage/uas.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/uas.c`
- Purpose: full USB Attached SCSI driver, separate from usb-storage, with native command queueing, streams support, and altsetting-based UAS binding.
- Important symbols: `struct uas_dev_info`, `struct uas_cmd_info`, command-state bitmask enum, `uas_submit_urbs()`, completion handlers, queuecommand/error handlers, reset/suspend/disconnect lifecycle, and `uas_driver`.
- Dependencies: USB/UAS headers, SCSI midlayer, `uas-detect.h`, `scsiglue.h`, and quirk flags shared with usb-storage.
- Integration role: registers its own `usb_driver`, claims UAS or bulk/SCSI interfaces when appropriate, allocates a `Scsi_Host`, maps four UAS endpoints, and manages command tags/streams directly.
- Risks: correctness depends on `cmdinfo->state` transitions across command, sense, and data URBs; completion ordering is intentionally flexible and guarded by `uas_try_complete()`.
- Risks: error handling does not send true device abort task management; `uas_eh_abort_handler()` only detaches local references and kills URBs, then reports failure.
- Risks: workqueue ownership matters. The dedicated reclaim-safe workqueue exists specifically to avoid deadlocks during EH/PM; reusing a generic queue would violate those assumptions.
- Study notes: non-streams operation delays data URB submission until READ_READY/WRITE_READY; streams mode submits data URBs up front. Queue depth is either 32 on non-SuperSpeed or returned by `usb_alloc_streams()`.
- Study notes: probe path switches interface altsetting to UAS, configures endpoints, reserves two tags (`qdepth - 2` usable), and schedules asynchronous host scan.
