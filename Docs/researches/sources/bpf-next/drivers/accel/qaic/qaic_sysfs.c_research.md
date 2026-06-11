# Research: sources/bpf-next/drivers/accel/qaic/qaic_sysfs.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_sysfs.c`
- Purpose: exports per-DBC state through sysfs and emits uevents when DBC state changes.
- Important symbols/configuration: `struct dbc_attribute`, `dbc_state_show()`, `set_dbc_state()`, and generated attribute names `dbc%d_state`.
- Dependencies: DRM accel device kobject, `qdev->dbc[].state`, and callers across control/data/SSR paths.
- Integration role: lightweight user-visible state channel for DBC assignment/reset/SSR transitions; `set_dbc_state()` also sends `KOBJ_CHANGE` with `DBC_ID` and `DBC_STATE` env vars.
- Risks: state changes are not explicitly locked here, so callers rely on higher-level serialization; sysfs creation/removal loops must stay consistent with `num_dbc`.
