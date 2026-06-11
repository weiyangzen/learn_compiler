# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi.h`
Purpose: small public interface for the VLV DSI block. Important symbols are `vlv_dsi_wait_for_fifo_empty()`, `vlv_dsi_min_cdclk()`, and `vlv_dsi_init()`, with `#ifdef I915` stubs for non-i915 builds. Integration role is to decouple callers from the concrete implementation file; risk surface is low, and study focus should stay on where these hooks are consumed in the display enable/clock code.
