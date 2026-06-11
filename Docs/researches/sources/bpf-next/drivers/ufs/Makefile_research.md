# Research: sources/bpf-next/drivers/ufs/Makefile

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/Makefile`
- Purpose: top-level build orchestration for UFS.
- Important symbols/config: `obj-$(CONFIG_SCSI_UFSHCD) += core/ host/`.
- Dependencies: only builds when `CONFIG_SCSI_UFSHCD` is enabled.
- Integration role: enforces link order where `core/` is linked before vendor `host/` drivers.
- Risks/study notes: the comment indicates ordering matters for initialization, so moving objects between directories can create subtle probe/init regressions.
