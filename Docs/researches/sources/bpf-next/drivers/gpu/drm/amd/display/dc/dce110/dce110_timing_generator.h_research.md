# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.h

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.h`
- Purpose: interface and shared data definitions for DCE11 timing generators.
- Important symbols: GSL delay macros, `trigger_source_select`, `trigger_polarity_select`, `dce110_timing_generator_offsets`, `struct dce110_timing_generator`, `DCE110TG_FROM_TG`, and the full function prototypes.
- Dependencies: generic `timing_generator.h`, controller IDs from `grph_object_id.h`.
- Integration role: common header used by DCE11, DCE11 underlay, DCE12, and DCE6 implementations that reuse the same base object layout and APIs.
- Risks: comments indicate cross-generation assumptions about matching register layouts; struct contains fields only some generations use (`derived_offsets`, DCE12 minimums).
- Study notes: good map of which capabilities the timing-generator abstraction exposes in DAL.
