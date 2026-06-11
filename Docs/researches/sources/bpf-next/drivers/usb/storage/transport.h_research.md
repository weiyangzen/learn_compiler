# Research: sources/bpf-next/drivers/usb/storage/transport.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/transport.h`
- Purpose: public header for usb-storage transport-layer return codes and exported transport/reset APIs.
- Important configuration/constants: `USB_STOR_XFER_*` severity-ordered transfer results, `USB_STOR_TRANSPORT_*` command results, and `US_CBI_ADSC`.
- Dependencies: includes `linux/blkdev.h`; expects `struct us_data` and `struct scsi_cmnd` from transitive includes.
- Integration role: consumed by `usb.c`, transport implementations, and any subdriver needing the common transfer helpers.
- Risk/study note: the explicit distinction between transfer result and transport result drives later error recovery; mixing them would mis-handle auto-sense and reset escalation.
