# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark_regs.h

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark_regs.h`

Purpose: register definitions for MBUS, DBUF slice control, watermark latency reporting, and package C latency programming.

Important symbols/configuration:
- MBUS controls: `PIPE_MBUS_DBOX_CTL`, `MBUS_CTL`, with credits, hashing mode, join enable, joined-pipe selection, and translation throttle fields.
- DBUF slice control: `DBUF_CTL_S(slice)` with power state/request and tracker/min-tracker service fields.
- Watermark latency registers: `MTL_LATENCY_LP0_LP1`, `LP2_LP3`, `LP4_LP5`, `MTL_LATENCY_SAGV`.
- Package C latency: `LNL_PKG_C_LATENCY`, `LNL_ADDED_WAKE_TIME_MASK`, `LNL_PKG_C_LATENCY_MASK`.

Dependencies:
- `intel_display_reg_defs.h` for MMIO and field macros.

Integration role:
- Hardware description used by `skl_watermark.c` for reading latency tables, programming MBUS/DBUF behavior, and writing package C constraints.

Risks:
- Some fields are generation-specific aliases with different bit widths (`XE3P_*` vs earlier `MBUS_TRANSLATION_THROTTLE_MIN_*`, `DBUF_MIN_TRACKER_STATE_SERVICE_*`).

Study notes:
- Pair this with `pipe_mbus_dbox_ctl()`, `intel_dbuf_mdclk_cdclk_ratio_update()`, and `skl_setup_wm_latency()` to see how abstract watermark/DBUF policy reaches hardware.
