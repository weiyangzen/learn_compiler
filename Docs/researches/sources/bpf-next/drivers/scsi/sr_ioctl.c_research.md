# Research: sources/bpf-next/drivers/scsi/sr_ioctl.c

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/sr_ioctl.c`
- Purpose: implements generic-cdrom-facing ioctl/audio control helpers and the common SCSI packet-command execution path for `sr`.
- Important symbols: module parameter `xa_test`; TOC helpers `sr_read_tochdr()`/`sr_read_tocentry()`; `sr_fake_playtrkind()` compatibility shim; `sr_do_ioctl()` retry/error mapping core; user-facing helpers `sr_tray_move()`, `sr_lock_door()`, `sr_drive_status()`, `sr_disk_status()`, `sr_get_last_session()`, `sr_get_mcn()`, `sr_select_speed()`, `sr_audio_ioctl()`; raw-sector helpers `sr_read_cd()`, `sr_read_sector()`, `sr_is_xa()`.
- Dependencies: SCSI execution helpers, cdrom ioctls, and `sr.h`; calls `sr_set_blocklength()` from `sr_vendor.c`.
- Integration role: translates high-level cdrom operations into MMC/SCSI packet commands and centralizes sense-to-errno behavior in `sr_do_ioctl()`.
- Risks: repeated heap allocations for tiny TOC/MCN buffers; `sr_do_ioctl()` retries `UNIT_ATTENTION` and “becoming ready” up to 10 times with sleeps, which affects ioctl latency; blocklength switching in `sr_read_sector()` mutates device state and must be restored.
- Study notes: `sr_is_xa()` is intentionally disabled by default because probing can trigger firmware bugs.
