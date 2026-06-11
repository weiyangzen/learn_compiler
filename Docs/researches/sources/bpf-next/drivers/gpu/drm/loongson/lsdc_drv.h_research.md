# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_drv.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_drv.h`
Purpose: central shared header for the Loongson driver stack. Important symbols are the descriptor types (`lsdc_desc`, `loongson_gfx_desc`), all major runtime objects (`lsdc_device`, `lsdc_crtc`, `lsdc_primary`, `lsdc_cursor`, `lsdc_display_pipe`), ops tables, conversion helpers, and MMIO accessor inlines. Integration role: this is the internal ABI for every `lsdc_*` translation unit and the best map of object relationships.
