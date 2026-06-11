# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_warpdrive.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_warpdrive.c`
- Purpose: enables and programs “WarpDrive” direct I/O, bypassing RAID-volume I/O translation for eligible RAID0 requests by rewriting them to member-disk LBAs/handles.
- Important symbols: `_warpdrive_disable_ddio()` clears `direct_io_enabled` across all volumes; `mpt3sas_get_num_volumes()` counts RAID volumes; `mpt3sas_init_warpdrive_properties()` validates whether a volume is eligible and fills per-volume geometry; `mpt3sas_setup_direct_io()` rewrites READ/WRITE(10/16) requests to physical-disk targets.
- Dependencies: RAID config-page helpers from `mpt3sas_base.h`, `_raid_device` metadata, `scsi_cmnd`, and unaligned CDB helpers from `<linux/unaligned.h>`.
- Integration role: this is an optimization layer for a very narrow hardware/firmware mode: single exposed RAID0 WarpDrive volumes with compatible member geometry.
- Risks: stripe/block size validation only checks the first set bit via `find_first_bit()`, so non-power-of-two values would still yield an exponent rather than being rejected explicitly. Direct I/O is limited to single-stripe READ/WRITE(10/16) requests and silently falls back otherwise.
- Study notes: the eligibility checks are strict by design: more than one volume, exposed member disks, unsupported member LBA width, non-RAID0, or oversized member count all disable the feature.
