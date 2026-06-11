# Research: sources/bpf-next/drivers/regulator/bd9571mwv-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bd9571mwv-regulator.c`
- Purpose: regulator driver for ROHM BD9571MWV-M and BD9574MWF-M, with simple voltage-monitor style regulators plus suspend/resume handling for DDR backup-power mode.
- Important symbols/configuration: `struct bd9571mwv_reg` stores regmap plus backup-mode state and `rstbmode` policy. `avs_ops` handles `VD09` using monitor-state-dependent register selection via `bd9571mwv_avs_get_moni_state()`. `reg_ops` programs `DVFS`; `vid_ops` exposes read-only voltage-monitor rails. `regulators[]` defines `VD09`, `VD18`, `VD25`, `VD33`, and `DVFS`.
- Dependencies: ROHM generic and BD9571-specific MFD headers, regulator core, regmap, optional PM sleep support for sysfs and suspend hooks.
- Integration role: `bd9571mwv_regulator_probe()` registers all supported regulators, skipping non-DVFS rails on BD9574, then parses parent DT properties `rohm,ddr-backup-power`, `rohm,rstbmode-level`, and `rohm,rstbmode-pulse`. Under `CONFIG_PM_SLEEP`, it exposes `backup_mode` sysfs and saves/restores backup mode across suspend/resume.
- Risks: AVS writes/readbacks are indirect through a monitor-selected register bank; wrong monitor state means wrong voltage register. Backup mode policy is split between DT mode flags, runtime sysfs toggling, and suspend hooks; the code rejects conflicting `rstbmode` properties but otherwise trusts register semantics.
- Study notes: unlike the larger ROHM PMIC drivers, this one is small and centered on two special behaviors: dynamic AVS bank selection and suspend-time backup-mode management.
