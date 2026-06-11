# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-config.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-config.c`
- Purpose: Runtime machinery for applying feature/config descriptors to device-specific config instances by copying values into driver-owned register storage and reading back saved values on disable.
- Important symbols: `cscfg_set_reg()` applies plain, masked, or 64-bit values; `cscfg_save_reg()` snapshots `VAL_SAVE` registers; `cscfg_init_reg_param()` binds a parameter instance to a register instance; `cscfg_reset_feat()` restores descriptor defaults.
- Config enable path: `cscfg_csdev_enable_config()` chooses either `cscfg_update_presets()` or `cscfg_update_curr_params()`, then calls `cscfg_prog_config(..., true)`; disable calls `cscfg_prog_config(..., false)`.
- Dependencies: uses spinlocks supplied by per-device feature instances, descriptor layouts from `coresight-config.h`, and CoreSight devices for logging.
- Risks/study notes: preset application is positional across all feature parameters rather than name-based, so descriptor ordering is ABI-like; masked writes operate on the current driver-side cached value, not direct hardware reads in this file.
