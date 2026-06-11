# Research: sources/bpf-next/drivers/scsi/bnx2i/bnx2i_sysfs.c

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_sysfs.c`
- Purpose: exposes per-HBA sysfs tuning knobs for queue sizing.
- Important symbols: `bnx2i_dev_to_hba()` maps a sysfs `device` to `bnx2i_hba`; `bnx2i_show_sq_info`/`bnx2i_set_sq_info` control `hba->max_sqes`; `bnx2i_show_ccell_info`/`bnx2i_set_ccell_info` control `hba->num_ccell`; `bnx2i_dev_groups` is consumed by the SCSI host template.
- Dependencies: SCSI host/class helpers (`class_to_shost`, `iscsi_host_priv`) and constants from `bnx2i.h`.
- Integration role: lets admins change send queue and command-cell sizing before connections are active; those values are then used during HBA/session setup in `bnx2i_iscsi.c`.
- Risks: writes are rejected only by printing and returning `0` when `ofld_conns_active` is nonzero, so userspace gets a weak error signal; no extra locking protects the tunables beyond the “no active connections” check; parsing accepts only hex-style input via `sscanf(" 0x%x ")`.
- Study notes: pair this with `bnx2i_alloc_hba()` to see how defaults are selected and how sysfs overrides affect `max_sqes`, `max_cqes`, and `num_ccell`.
