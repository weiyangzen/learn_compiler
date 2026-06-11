# Research: sources/bpf-next/drivers/gpu/drm/i915/display/icl_dsi.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/icl_dsi.h`
- Purpose: minimal public interface for the ICL DSI block.
- Important symbols: `icl_dsi_init()` and `icl_dsi_frame_update()`.
- Dependencies/config: forward-declares only the Intel display state types it needs.
- Integration role: lets platform/connector discovery code instantiate DSI, and lets runtime code request TE-driven frame updates.
- Risks: none in the header itself; all complexity is in the implementation.
- Study notes: this file is only the entry surface for `icl_dsi.c`.
