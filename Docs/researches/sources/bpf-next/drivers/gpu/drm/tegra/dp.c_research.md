# Research: sources/bpf-next/drivers/gpu/drm/tegra/dp.c

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dp.c`
Purpose: generic DisplayPort/eDP link capability parsing, link configuration, rate bookkeeping, and full/fast link training logic used by Tegra DP outputs.

Important symbols/configuration:
- Link capability/reset helpers: `drm_dp_link_caps_reset()`, `drm_dp_link_reset()`, `drm_dp_link_caps_copy()`.
- Rate management: `drm_dp_link_add_rate()`, `drm_dp_link_remove_rate()`, `drm_dp_link_update_rates()`.
- Sink probing/config: `drm_dp_link_probe()`, `drm_dp_link_configure()`, `drm_dp_link_choose()`.
- Training state machine: `drm_dp_link_train_init()`, `drm_dp_link_train()`, plus internal clock-recovery/equalization helpers.
- eDP handling: parses `DP_EDP_DPCD_REV`, `DP_SUPPORTED_LINK_RATES`, alternate scrambler reset.

Dependencies:
- DRM DP helper/DPCD APIs and DRM mode/display info.
- `dp.h` local types and ops callbacks.

Integration role:
- Abstracts common DP training away from a controller-specific SOR/encoder implementation.
- Uses `drm_dp_link_ops` callbacks so hardware-specific code can apply electrical/training settings before DPCD writes.

Risks:
- `drm_dp_link_train()` checks `drm_dp_link_train_valid()` immediately after `drm_dp_link_train_init()`, so fast training is effectively unreachable from this call path because the freshly reset state is invalid.
- `drm_dp_link_choose()` only considers fixed rates `{162000, 270000, 540000}` and ignores `link->rates[]` gathered from eDP 1.4 supported-link-rates.
- `drm_dp_link_probe()` ignores `drm_dp_link_add_rate()` return codes, so duplicate/full-table conditions are silently dropped.

Study notes:
- The file separates sink capability discovery from the actual training loop cleanly.
- Training requests and sink adjustments are stored per lane in `drm_dp_link_train_set`; callbacks must program hardware from that structure.
