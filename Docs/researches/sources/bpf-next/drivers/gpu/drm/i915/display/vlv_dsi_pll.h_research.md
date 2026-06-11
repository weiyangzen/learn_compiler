# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_pll.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_pll.h`
Purpose: declarations for the VLV/BXT DSI PLL helpers and debug assertions. Important symbols are the compute/enable/disable/get_pclk/reset_clocks entry points and `bxt_dsi_pll_is_enabled()`/assert helpers under `I915`. Integration role is interface-only plumbing between display sequencing code and PLL implementation; study note is that the header cleanly separates VLV and BXT families, which mirrors the split in the implementation.
