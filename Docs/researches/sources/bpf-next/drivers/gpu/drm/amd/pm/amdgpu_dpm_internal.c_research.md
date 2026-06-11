# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/amdgpu_dpm_internal.c

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/amdgpu_dpm_internal.c`
- Purpose: helper logic for deriving the current display configuration that PM code feeds into clock/power decisions.
- Important symbols/configuration:
  - Single function: `amdgpu_dpm_get_display_cfg(struct amdgpu_device *adev)`.
  - Operates on `adev->pm.pm_display_cfg`, filling `min_vblank_time`, `vrefresh`, `crtc_index`, `line_time_in_us`, `display_clk`, and `num_display`.
  - Iterates active CRTCs only, populating `displays[num_crtcs++]` with `controller_id` and `pixel_clock`.
- Dependencies:
  - DRM mode objects (`drm_device`, `drm_crtc`, `mode_config.crtc_list`, `drm_mode_vrefresh`).
  - AMDGPU display types (`amdgpu_crtc`, `amdgpu_connector`) and conversion helpers.
- Integration role: bridges DRM display state into the PM-side `amd_pp_display_configuration` structure, which backend PM logic can use for memory-clock switching and display-aware power decisions.
- Risks:
  - The function updates fields in `pm_display_cfg` incrementally but does not visibly reset all of them first; correctness depends on callers zeroing or reinitializing the struct elsewhere.
  - The array write `displays[num_crtcs++]` assumes the destination capacity matches the maximum active display count.
  - Legacy non-DC behavior forces `vblank_time_us = 0` above 120 Hz to disable mclk switching; that is policy embedded in a data-collection helper.
- Study notes:
  - `min_vblank_time` is initialized to `0xffffffff` as a sentinel meaning “displays off”.
  - The chosen `crtc_index` is the smallest active CRTC ID, not simply the first list entry.
