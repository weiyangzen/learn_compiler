# Research: sources/bpf-next/include/scsi/scsi_dh.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_dh.h`
Purpose: SCSI device handler infrastructure contract for path management / multipath-like helpers. Important symbols are the `SCSI_DH_*` result namespace, `activate_complete` callback type, `struct scsi_device_handler`, and config-gated attach/activate/set-param wrappers. Dependencies are request queues and `scsi_device.h`. Integration role: lets pluggable device handlers attach to `request_queue`s and intercept sense handling, activation, request prep, rescans, and parameter updates. Risks/study notes: return-code ranges distinguish device, transport, and generic/driver failures; when `CONFIG_SCSI_DH` is off, stubs return success or `NOSYS`-style errors, so behavior changes materially by config.
