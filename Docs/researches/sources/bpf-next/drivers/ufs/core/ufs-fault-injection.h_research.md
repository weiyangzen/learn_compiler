# Research: sources/bpf-next/drivers/ufs/core/ufs-fault-injection.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-fault-injection.h`
- Purpose: header for optional UFS fault-injection hooks.
- Important symbols/config: declarations under `CONFIG_SCSI_UFS_FAULT_INJECTION`, otherwise stub inlines returning safe defaults.
- Integration role: allows core/error paths to call fault injection unconditionally.
- Risks/study notes: disabled-config behavior is fully compiled out, so tests relying on injection need the config enabled.
