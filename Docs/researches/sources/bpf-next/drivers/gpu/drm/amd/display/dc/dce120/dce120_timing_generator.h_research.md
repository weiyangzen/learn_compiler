# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.h

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.h`
- Purpose: declaration header for the DCE120 timing-generator constructor.
- Important symbols: `dce120_timing_generator_construct`.
- Dependencies: generic `timing_generator.h`, controller IDs, and shared DCE110 TG definitions.
- Integration role: exposes DCE12 constructor while reusing DCE110’s base struct and offset type.
- Risks: inheritance-by-struct-reuse couples DCE12 closely to DCE11 header layout.
- Study notes: small header because most shared interface comes from `dce110_timing_generator.h`.
