# Research: sources/bpf-next/drivers/usb/storage/scsiglue.h

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/scsiglue.h`
- Purpose: header for the SCSI glue exports used across usb-storage subdrivers.
- Important symbols/config: declarations for `usb_stor_report_device_reset()`, `usb_stor_report_bus_reset()`, `usb_stor_host_template_init()`, and exported sense template `usb_stor_sense_invalidCDB`.
- Dependencies/integration: lets protocol/transport quirks reuse standard reset reporting and host-template setup.
- Risks/study notes: no logic here; it defines the small public contract between subdrivers and the shared SCSI glue.
