# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.h

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.h`
- Purpose: minimal constructor declaration for DCE6 hardware sequencing.
- Important symbols:
  - `dce60_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration:
  - Simple include wrapper around core/private sequencer types.
- Risks:
  - No explicit declaration of the DCE6-only front-end/FBC helpers; they remain internal to the `.c` file.
- Study notes:
  - Like other small variant headers, this signals that most behavior is inherited or hidden behind constructor-installed vtables.
