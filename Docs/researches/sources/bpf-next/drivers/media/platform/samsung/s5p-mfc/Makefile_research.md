# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/Makefile

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/Makefile`
- Purpose: aggregates the MFC driver objects into the `s5p-mfc.o` composite module.
- Important symbols: version-neutral core files (`s5p_mfc.o`, `*_ctrl.o`, `*_pm.o`, `*_intr.o`) plus version-specific operation/command backends (`*_opr_v5.o`, `*_opr_v6.o`, `*_cmd_v5.o`, `*_cmd_v6.o`).
- Dependencies/integration: tied directly to `CONFIG_VIDEO_SAMSUNG_S5P_MFC`; shows the driver is split between common logic and hardware-version dispatch tables.
- Risks/study notes: missing per-version file entries would silently drop support; build composition also reveals that v7/v8/v10/v12 reuse the v6 command path.
