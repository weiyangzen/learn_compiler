# Research: sources/bpf-next/drivers/ufs/Kconfig

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/Kconfig`
- Purpose: top-level UFS driver menu entry.
- Important symbols/config: `menuconfig SCSI_UFSHCD` is the main tristate; depends on `SCSI && SCSI_DMA`; selects `PM_DEVFREQ`, `DEVFREQ_GOV_SIMPLE_ONDEMAND`, and `NLS`.
- Dependencies: conditionally pulls in `drivers/ufs/core/Kconfig` and `drivers/ufs/host/Kconfig` only when `SCSI_UFSHCD` is enabled.
- Integration role: establishes the build-time root for the whole UFS subsystem and forces devfreq/NLS support expected by the core.
- Risks/study notes: help text explicitly warns against modularizing if rootfs is on UFS; `depends on RPMB || !RPMB` is effectively always true and exists only to keep RPMB symbols visible to Kconfig dependency logic.
