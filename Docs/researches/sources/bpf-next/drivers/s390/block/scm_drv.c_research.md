# Research: sources/bpf-next/drivers/s390/block/scm_drv.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/scm_drv.c`
- Purpose: SCM bus driver wrapper that probes/removes SCM devices and forwards availability/change events into the block layer.
- Important symbols/config: `scm_probe`, `scm_remove`, `scm_notify`, global `scm_drv`, exported `scm_drv_init/cleanup`.
- Dependencies/integration: sits between the SCM core driver API (`scm_driver_register`) and `scm_blk_dev_setup/cleanup`; uses `dev_set_drvdata` to attach `struct scm_blk_dev`.
- Risks/study notes: `SCM_CHANGE` only logs and does not revalidate geometry or limits; `SCM_AVAIL` only clears write-prohibit state; probe rejects anything not already `OP_STATE_GOOD`.
