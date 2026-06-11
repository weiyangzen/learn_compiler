# Research: sources/bpf-next/drivers/regulator/db8500-prcmu.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/db8500-prcmu.c`
- Purpose: platform regulator driver exposing DB8500 PRCMU-controlled power rails and EPOD power-domain switches through the regulator framework.
- Important symbols: basic ops (`db8500_regulator_ops`) only track software enable state plus shared power-state reference count; switch ops (`db8500_regulator_switch_ops`) call `enable_epod()`/`disable_epod()` around PRCMU EPOD state transitions; `dbx500_regulator_info[]` is the full descriptor table.
- Configuration: descriptors include DT `of_match` names like `db8500_vape` and switch entries mapping to PRCMU `EPOD_ID_*`; some rails set fixed voltage or `exclude_from_power_state`, and some EPOD switches start with `is_enabled = true`.
- Dependencies: shared `dbx500-prcmu.h`, PRCMU API (`prcmu_set_epod()`), regulator core, platform data for per-regulator init data, optional debug hooks in `ux500_regulator_debug_init()`.
- Integration role: probe iterates the static table, registers every regulator with shared driver data, and initializes debugfs state dumping if enabled.
- Risks/study notes: enable/disable state is mostly software-tracked, not re-read from hardware; EPOD shared state is stored in global arrays `epod_on[]`/`epod_ramret[]`, so correctness depends on all state transitions going through this driver.
