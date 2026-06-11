# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.h`
- Small public header for the DML2.1 translation bridge, exposing init-param population, DC-state mapping, watermark extraction, HW resource mapping, plane lookup, and min-clock initialization.
- It forward-declares nearly everything, keeping compile dependencies low despite sitting between large DC and DML2 type systems.
- Integration role: consumed by wrapper/util code that needs the conversion routines without pulling in the full implementation.
- Risks: several prototypes reference DML2 types (`dml2_per_plane_programming`, `dml2_pipe_configuration_descriptor`, `dml2_per_stream_programming`) without visible forward declarations in this header, so correctness depends on include order in users.
- Study note: this header marks the boundary between “translation” concerns and higher-level wrapper orchestration.
