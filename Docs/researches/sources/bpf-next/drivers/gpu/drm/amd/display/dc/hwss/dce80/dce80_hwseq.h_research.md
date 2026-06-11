# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.h

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.h`
- Purpose: minimal header for constructing the DCE8 hardware sequencer.
- Important symbols:
  - `dce80_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration:
  - Same pattern as other variant headers: includes only core/private sequencer types and exports the constructor.
- Risks:
  - None visible beyond the general reliance on inherited implementation.
- Study notes:
  - Together with `dce80_hwseq.c`, this confirms DCE8 is represented as configuration of shared sequencer logic, not an independent implementation.
