# Research: sources/bpf-next/drivers/scsi/sr.c

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/sr.c`
- Purpose: main SCSI CD-ROM block driver implementation: probe/remove, request setup/completion, media-change handling, open/release/ioctl plumbing, capabilities detection, and packet/audio read support.
- Important symbols: `sr_template` registers the SCSI driver; `sr_dops` exposes generic cdrom operations; `sr_bdops` exposes block-device operations; `sr_check_events()` combines GET EVENT STATUS and TEST UNIT READY logic; `sr_init_command()` prepares `READ_10`/`WRITE_10`; `sr_done()` converts certain check-condition cases into partial success; `sr_probe()` allocates `scsi_cd`/`gendisk`; `get_sectorsize()` and `get_capabilities()` interrogate the drive.
- Dependencies: broad Linux block, PM, cdrom, and SCSI stack APIs; local helpers from `sr.h`, plus functions implemented in `sr_ioctl.c` and `sr_vendor.c`.
- Integration role: this is the central adapter between generic block/cdrom interfaces and underlying SCSI MMC devices, including runtime PM, disk event reporting, and command construction.
- Risks: media-change detection is heuristic and maintains mismatch suppression state (`ignore_get_event`); `sr_done()` reads fixed-format sense bytes directly and assumes current-sense layout; `sprintf()` is used for `disk_name`/`cdi.name`; capacity adjustment around end-of-media is subtle and tied to 2K-sector quirks.
- Study notes: the driver deliberately refuses I/O when `device->changed` is set until revalidation; `sr_read_cdda_bpc()` uses ad hoc request allocation and raw `GPCMD_READ_CD` for audio sectors, separate from the normal block path.
