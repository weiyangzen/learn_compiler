# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-core.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-core.c`
- Purpose: owns VIMC’s hard-coded topology and module lifecycle, defining entity instances, pad links, ancillary links, allocator selection, and the registration/teardown path for the whole media graph.
- Risks/study notes: the pipeline is static and index-based, so `ent_config[]`, `data_links[]`, and `ancillary_links[]` must stay in sync; ancillary links use raw numeric indices instead of enum names in the initializer, which is functional but brittle; `find_font("VGA8x16")` is a hard startup dependency for sensor OSD text.
