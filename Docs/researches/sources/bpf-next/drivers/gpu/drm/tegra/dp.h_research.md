# Research: sources/bpf-next/drivers/gpu/drm/tegra/dp.h

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dp.h`
Purpose: type definitions and public API for Tegra’s generic DP link/training helper layer.

Important symbols/configuration:
- Capability/state structs: `drm_dp_link_caps`, `drm_dp_link_train_set`, `drm_dp_link_train`, `drm_dp_link`.
- Hardware hook interface: `drm_dp_link_ops` with `apply_training` and `configure`.
- Bitfield helpers: `DP_TRAIN_VOLTAGE_SWING_LEVEL`, `DP_TRAIN_PRE_EMPHASIS_LEVEL`, `DP_LANE_POST_CURSOR`.
- Public APIs for rate management, probing/configuration, mode choice, and training.

Dependencies:
- Linux types and forward declarations for DRM DP aux/mode/info types.

Integration role:
- Serves as the contract between controller-specific DP code and the reusable logic in `dp.c`.
- `drm_dp_link` owns both discovered sink caps and active training/configuration state.

Risks:
- API exposes mutable `train` state directly; callers can invalidate assumptions if they modify it between probe/configure/train phases.
- The comments document `rates[]` as eDP 1.4-specific extra rates, but `dp.c` mode selection currently does not consume them.

Study notes:
- Read `drm_dp_link` as the persistent object; `drm_dp_link_train` is the transient training sub-state.
- `ops` and `aux` must be populated by the embedding driver before training/configuration calls.
