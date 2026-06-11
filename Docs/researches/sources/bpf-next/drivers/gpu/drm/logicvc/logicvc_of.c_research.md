# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_of.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_of.c`
Purpose: DT property schema parser for LogiCVC, with string-to-value conversion tables and typed parsing helpers for driver and layer properties. Important symbols are `logicvc_of_properties[]`, `logicvc_of_property_parse_u32`, `logicvc_of_property_parse_bool`, and `logicvc_of_node_is_layer()`. Risks/study notes: `LOGICVC_OF_PROPERTY_LAYER_COLORSPACE` advertises `yuv` in the string table but its allowed range is RGB-only, so the visible code suggests a config/schema inconsistency worth checking.
