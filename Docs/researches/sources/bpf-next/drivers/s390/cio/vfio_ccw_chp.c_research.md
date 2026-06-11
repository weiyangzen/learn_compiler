# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_chp.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_chp.c`
- Purpose: VFIO CCW channel-path-related status regions for SCHIB snapshots and queued CRWs.
- Important symbols: `vfio_ccw_schib_region_read`, `vfio_ccw_crw_region_read`, `vfio_ccw_register_schib_dev_regions`, `vfio_ccw_register_crw_dev_regions`.
- Dependencies: subchannel access via `to_subchannel`, `cio_update_schib`, VFIO region plumbing, queued CRW list in `vfio_ccw_private`, and optional `eventfd_signal`.
- Integration role: presents read-only device regions so userspace can poll subchannel information and consume queued channel-report words.
- Risks: CRW dequeue happens before `io_mutex` acquisition, so list access relies on external serialization assumptions not visible here. SCHIB reads refresh hardware state on every access and can fail with `-ENODEV`.
- Study notes: CRW region behaves like a single-entry pop interface plus eventfd re-notification if more entries remain.
