# Research: sources/bpf-next/drivers/cdrom/cdrom.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/cdrom/cdrom.c`
Purpose: the uniform Linux CD-ROM core. It provides registration, open/release policy, media-change tracking, common ioctl handling, MMC packet-command helpers, DVD auth/structure access, MRW/DVD-RAM writeability handling, changer support, CDDA reading, and sysctl exposure.

Important symbols/configuration: central object is `struct cdrom_device_info` operated through `struct cdrom_device_ops`; `CDROM_CAN()` masks capability bits against driver-provided `cdi->mask`; module parameters/sysctl-backed defaults are `debug`, `autoclose`, `autoeject`, `lockdoor`, `check_media_type`, `mrw_format_restart`; exported APIs include `register_cdrom()`, `unregister_cdrom()`, `cdrom_open()`, `cdrom_release()`, `cdrom_ioctl()`, `cdrom_multisession()`, `cdrom_read_tocentry()`, `cdrom_mode_sense()`, `cdrom_mode_select()`, `cdrom_get_last_written()`, and `cdrom_probe_write_features()`.

Dependencies: block layer, SCSI/MMC packet-command definitions, `linux/cdrom.h`, usercopy helpers, sysctl/procfs, and low-level drivers supplying `cdrom_device_ops`. Generic MMC behavior relies heavily on `generic_packet()`.

Integration role: low-level CD drivers register `gendisk` + `cdrom_device_info`; this file then standardizes userspace-visible behavior and device policy. The ioctl path first handles generic uniform commands, then MMC packet-based commands when supported, and finally falls back to legacy audio ioctl hooks. It also propagates write-capability state into `set_disk_ro()` during registration.

Risks: very large, stateful legacy core with many policy branches. Concurrency is mixed: `cdrom_list` is mutex-protected, but media-change event buffering explicitly lacks proper locking. Many paths rely on low-level ops behaving consistently with advertised capabilities. Some flows retry with alternate MMC commands or block sizes, and errors are intentionally softened for compatibility. The MRW/DVD writeability logic is subtle and tied to feature probing order before `register_cdrom()`.

Study notes: start with lifecycle and dispatch: `register_cdrom()`, `cdrom_open()/cdrom_release()`, `cdrom_ioctl()`, then `mmc_ioctl()`. After that, read feature-specific helpers in clusters: MRW/DVD write handling, TOC/audio/CDDA helpers, changer support, and sysctl state propagation. The file is both policy engine and protocol adapter, so distinguish user-facing decisions from packet-command marshalling.
