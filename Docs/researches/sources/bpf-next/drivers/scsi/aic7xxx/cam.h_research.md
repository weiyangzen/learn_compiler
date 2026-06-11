# Research: sources/bpf-next/drivers/scsi/aic7xxx/cam.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/cam.h`
- Purpose: CAM compatibility definitions carried into the Linux port, mainly status codes, async event codes, and simple data-direction flags.
- Important symbols/config: `cam_status` enum, `ac_code` enum, `ccb_flags`, wildcard constants `CAM_*_WILDCARD`.
- Dependencies/integration: transaction status values are packed into `scsi_cmnd->result` via wrappers in `aic7xxx_osm.h`; async event codes drive `ahc_send_async()`.
- Risks/study notes: status mapping is cross-platform compatibility glue, not native Linux API; understanding completions requires following both CAM status and later translation to Linux `DID_*` in `ahc_linux_queue_cmd_complete()`.
