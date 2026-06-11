# Research: sources/bpf-next/drivers/ufs/core/Kconfig

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/Kconfig`
- Purpose: feature toggles for optional UFS core subsystems.
- Important symbols/config: `SCSI_UFS_BSG`, `SCSI_UFS_CRYPTO`, `SCSI_UFS_FAULT_INJECTION`, `SCSI_UFS_HWMON`.
- Dependencies: BSG selects `BLK_DEV_BSGLIB`; crypto depends on `BLK_INLINE_ENCRYPTION`; fault injection depends on `FAULT_INJECTION`; hwmon depends on `SCSI_UFSHCD=HWMON || HWMON=y`.
- Integration role: gates compilation of optional control/debug/monitoring modules that appear throughout `drivers/ufs/core`.
- Risks/study notes: these symbols materially change runtime interfaces (`bsg`, hwmon nodes, fault injection, inline crypto), so ABI/debug surface depends heavily on config.
