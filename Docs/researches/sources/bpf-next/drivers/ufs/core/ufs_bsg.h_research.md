# Research: sources/bpf-next/drivers/ufs/core/ufs_bsg.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs_bsg.h`
- Purpose: optional BSG interface declarations.
- Important symbols/config: `ufs_bsg_probe()` / `ufs_bsg_remove()` are real under `CONFIG_SCSI_UFS_BSG`, stubbed otherwise.
- Integration role: lets the main core include BSG setup without local `#ifdef`s.
- Risks/study notes: disabled-config stub returns success, so probe code may appear to succeed without creating any userspace endpoint.
