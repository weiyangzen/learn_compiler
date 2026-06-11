# Research: sources/bpf-next/drivers/usb/storage/scsiglue.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/scsiglue.c`
- Purpose: usb-storage’s main SCSI-host glue layer, bridging `us_data` to the SCSI midlayer, device quirks, queueing, error handling, `/proc/scsi`, and sysfs.
- Important symbols/config: `usb_stor_host_template` defines queueing, EH handlers, DMA alignment, default `max_sectors`, and sysfs group; `sdev_configure()` applies many transport/media quirks (`fix_capacity`, mode-sense preferences, VPD suppression, `no_write_same`, etc.); `queuecommand_lck()` enqueues one active command into `us->srb`.
- Dependencies/integration: depends on transport/protocol layers for actual execution and reset; exports `usb_stor_host_template_init()` and `usb_stor_sense_invalidCDB` for subdrivers and quirk handlers.
- Risks/study notes: this file centralizes many policy decisions keyed off `us->fflags`, so behavior can change materially without touching device-specific code; only one command per device is queued at once; abort/reset logic is tightly synchronized around `us->dflags`, host lock, and `us->notify`.
