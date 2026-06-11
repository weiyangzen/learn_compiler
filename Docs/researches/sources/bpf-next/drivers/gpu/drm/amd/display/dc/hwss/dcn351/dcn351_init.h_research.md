# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.h

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.h`
- Purpose: constructor declaration for the DCN3.5.1 sequencer.
- Important symbols/configuration: `dcn351_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration: called by generation selection code during device/resource initialization.
- Risks/study notes: header is intentionally minimal; the interesting part is the function-table composition in `dcn351_init.c`, not this declaration itself.
