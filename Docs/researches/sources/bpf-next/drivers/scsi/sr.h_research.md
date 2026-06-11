# Research: sources/bpf-next/drivers/scsi/sr.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/sr.h`
- Purpose: shared declarations and state for the SCSI CD-ROM driver family (`sr.c`, `sr_ioctl.c`, `sr_vendor.c`).
- Important symbols: `Scsi_CD`/`struct scsi_cd` stores capacity, media/session state, GET_EVENT/TUR mismatch tracking, `cdrom_device_info`, mutex, and disk pointer; `MAX_RETRIES`, `SR_TIMEOUT`, `IOCTL_TIMEOUT`; `sr_printk()` wrapper; prototypes for ioctl/vendor helpers.
- Dependencies: `linux/mutex.h`; forward-declares `struct scsi_device`; function prototypes depend on cdrom/SCSI types from includers.
- Integration role: establishes the common per-device object and cross-file contracts.
- Risks: several flags are bitfields mixed with booleans, so layout is compiler-sensitive but only used in-kernel; comments show legacy semantics that are still behaviorally important.
- Study notes: `ignore_get_event`, `tur_changed`, and `get_event_changed` are key to understanding the event logic in `sr.c`.
