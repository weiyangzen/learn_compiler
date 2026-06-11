# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/manager-sysfs.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/manager-sysfs.c`
- Purpose: sysfs exposure for overlay manager properties such as attached display, default color, transparency keying, alpha blending, and CPR coefficients.
- Important symbols: per-attribute show/store handlers, `manager_sysfs_attrs`, `manager_attr_show()/store()`, `dss_manager_kobj_init()/uninit()`.
- Dependencies: manager callbacks (`get_device`, `get_manager_info`, `set_manager_info`, `apply`), DSS feature flags, and generic kobject/sysfs support.
- Integration role: user/kernel configuration surface for DSS managers; writes update manager state and immediately apply DISPC config.
- Risks: most stores perform read-modify-write plus `apply()` with no explicit locking here; `manager_display_store()` disconnects old device before connecting new one, so failures can leave no display attached.
- Study notes: `trans_key_type` is string-mapped, `cpr_coef` validates signed 10-bit coefficient range, and alpha blending sysfs exists only when `FEAT_ALPHA_FIXED_ZORDER` is present.
