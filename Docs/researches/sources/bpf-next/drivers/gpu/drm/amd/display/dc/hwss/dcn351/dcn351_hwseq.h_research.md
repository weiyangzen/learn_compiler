# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.h

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.h`
- Purpose: prototype header for the DCN3.5.1 power-sequencing overrides.
- Important symbols/configuration: declares only the four override functions: gate/ungate calculation and HW block power up/down.
- Dependencies/integration: includes `hw_sequencer_private.h` for `struct dc`, `struct dc_state`, and `struct pg_block_update`.
- Risks/study notes: narrow API surface matches the implementation’s role as a delta over DCN3.5 rather than a full sequencer fork.
