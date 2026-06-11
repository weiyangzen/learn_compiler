# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-tpg110.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-tpg110.c`
- Purpose: SPI DRM panel driver for the TPO TPG110 LCD driver chip, which detects the attached panel resolution and exposes the corresponding fixed DRM mode.
- Important symbols/configuration: `struct tpg110_panel_mode` maps controller “magic” resolution values to DRM timings and bus flags; `struct tpg110` stores detected mode plus width/height from DT.
- Core behavior: `tpg110_startup()` deasserts reset, verifies SPI communication using `TPG110_TEST`, reads chip ID and resolution from controller registers, normalizes dual-scan 480x272, selects a matching mode, and forces software control over resolution/standby via `TPG110_CTRL2_RES_PM_CTRL`.
- Dependencies/integration: SPI 3-wire Hi-Z mode, reset GPIO, optional backlight from DT, physical dimensions from DT properties, and enable/disable implemented as standby-bit updates.
- Integration role: unlike most panel drivers, this one is partly a bridge/adapter for a panel-driver IC rather than a known fixed panel model.
- Risks/study notes: width/height are external DT data rather than panel-detected; register access uses unusual 7-bit turnaround handling on reads; the code reads/writes `TPG110_CTRL2_PM` as if it were a register address even though it is defined as a bit, which is a visible point to scrutinize.
