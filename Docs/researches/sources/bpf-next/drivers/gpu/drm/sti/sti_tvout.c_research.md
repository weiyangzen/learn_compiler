# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_tvout.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_tvout.c`
Implements the TV output glue block that creates three DRM encoders (HDMI TMDS, HDA DAC, DVO LVDS-like) and routes main/aux mixer outputs into per-output VIP/preformatter paths. Key helpers program color reorder, clipping, rounding, input selection, and RGB→YCbCr CSC matrices (`rgb_to_ycbcr_601`/`709`). Encoder enable hooks call `tvout_*_start()` based on output type and whether the attached CRTC is main or aux. Dependencies: DRM encoders, `sti_crtc_is_main()`, VTG sync IDs, reset control. Risks: routing logic is STiH407-specific, with some inverted bypass semantics called out in comments; connectors/bridges live in other files, so encoder type matching must stay aligned.
