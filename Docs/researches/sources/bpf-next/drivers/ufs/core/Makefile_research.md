# Research: sources/bpf-next/drivers/ufs/core/Makefile

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/Makefile`
- Purpose: object composition for the UFS core library object.
- Important symbols/config: `ufshcd-core.o` aggregates `ufshcd.o`, `ufs-sysfs.o`, `ufs-mcq.o`, `ufs-txeq.o`, plus optional feature objects keyed off config symbols.
- Dependencies: `CONFIG_RPMB`, `CONFIG_DEBUG_FS`, `CONFIG_SCSI_UFS_BSG`, `CONFIG_SCSI_UFS_CRYPTO`, `CONFIG_SCSI_UFS_FAULT_INJECTION`, `CONFIG_SCSI_UFS_HWMON`.
- Integration role: shows which source files are built into the main core object versus optional add-ons.
- Risks/study notes: feature files are not standalone modules here; they are linked into `ufshcd-core.o`, so initialization/teardown is owned by core code elsewhere.
