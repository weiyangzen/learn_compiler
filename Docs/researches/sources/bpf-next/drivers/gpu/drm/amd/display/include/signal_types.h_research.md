# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/signal_types.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/signal_types.h`
Purpose: signal-type enum plus classification helpers for HDMI/DP/DVI/LVDS/RGB/virtual outputs.

Important symbols/configuration: `enum signal_type` bit flags, `signal_type_to_string`, and inline predicates like `dc_is_dp_signal`, `dc_is_tmds_signal`, `dc_is_audio_capable_signal`, `dc_is_rgb_signal`.

Dependencies/integration: used broadly across display routing, HDCP mode selection, FreeSync packet logic, and output programming.

Risks: enum values are bit flags, but helpers mostly compare exact enum values rather than treat them as bitmasks; callers should not OR signal types unless downstream code explicitly supports it.

Study notes: this is the canonical signal taxonomy for the subset.
