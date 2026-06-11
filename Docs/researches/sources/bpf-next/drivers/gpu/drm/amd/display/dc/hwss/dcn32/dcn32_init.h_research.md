# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.h

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.h`
- Purpose: minimal constructor declaration for wiring the DCN3.2 sequencer into a `struct dc`.
- Important symbols/configuration: `dcn32_hw_sequencer_init_functions(struct dc *dc)`.
- Dependencies/integration: consumed by ASIC/resource construction code that chooses the proper sequencer generation.
- Risks/study notes: no policy here; value is purely as an entry point to the function-table binding in `dcn32_init.c`.
