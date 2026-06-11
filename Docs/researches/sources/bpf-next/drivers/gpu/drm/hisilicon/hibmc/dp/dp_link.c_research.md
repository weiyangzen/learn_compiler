# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_link.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_link.c`
- Purpose: executes DP link training, sink capability discovery, training pattern programming, and downgrade fallback.
- Important symbols/config: `hibmc_dp_get_serdes_rate_cfg()` maps DP bandwidth codes to SERDES encodings; CR and EQ phases are split across `hibmc_dp_link_training_cr_pre()`, `_cr()`, `_channel_eq()`; downgrade policy reduces rate first for CR failure, prefers lane reduction after CR-only success but EQ failure.
- Dependencies: DRM DP DPCD/link-status helpers, SERDES helpers, register field writes to PHY/video control, `dp->dpcd`, `dp->link.train_set`, and AUX channel access.
- Integration role: invoked from `hibmc_dp_mode_set()` before mode programming if channel EQ is not already complete.
- Risks/study notes: many failure paths return `0` with status bits cleared instead of hard errors, so outer retry logic depends on state flags; lane reduction uses `dp->link.cap.lanes--`, assuming only 2->1 transitions; pattern disable on error is best-effort, return value ignored.
