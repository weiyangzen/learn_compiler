# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_dsc_helper.h

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_dsc_helper.h`
- Purpose: tiny common DSC math helper for MSM display code.
- Important symbols: `msm_dsc_get_bytes_per_line()`.
- Dependencies: `struct drm_dsc_config` and DRM DSC helper headers.
- Integration role: shared inline used by timing-engine/DSI/DP code to derive compressed bytes-per-line before interface-specific conversion.
- Risks: minimal; correctness is only as good as `slice_count` and `slice_chunk_size` in the supplied DSC config.
- Study notes: this helper deliberately stops short of interface-specific pclk calculations.
