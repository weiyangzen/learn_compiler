# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mcif_wb.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mcif_wb.h`
- Purpose: interface for MCIF writeback buffer/arbitration/IRQ control and frame dumping.
- Important symbols: writeback format enum `mmhubbub_wbif_mode`, arbitration/IRQ parameter structs, `mcif_wb_frame_dump_info`, `mcif_wb`, and `mcif_wb_funcs`.
- Dependencies/integration: uses `dc_hw_types.h` for scaler and buffer parameter types; sits on the display writeback path.
- Risks/study notes: frame dump API exposes raw buffer pointers and pitches, so format/stride mismatches are a clear hazard; arbitration/watermark tuning is hardware-specific and likely timing-sensitive.
