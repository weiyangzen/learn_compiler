# Research: sources/bpf-next/drivers/accel/qaic/Makefile

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/qaic/Makefile`
- Purpose: object composition for the QAIC driver.
- Important symbols/config: builds monolithic `qaic.o` from controller/data/control/SSR/sysfs/timesync/etc.; conditionally adds `qaic_debugfs.o` under `CONFIG_DEBUG_FS`.
- Dependencies: tied to `CONFIG_DRM_ACCEL_QAIC`.
- Integration role: identifies major source modules present in the QAIC subsystem.
- Risks: none directly; useful for spotting cross-file ownership.
- Study notes: no per-family split at build level, so runtime branching handles AIC100 vs AIC200.
