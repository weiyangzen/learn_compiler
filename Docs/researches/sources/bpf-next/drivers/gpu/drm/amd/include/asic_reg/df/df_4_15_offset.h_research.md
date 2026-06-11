# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_15_offset.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_15_offset.h`
- Purpose: a very narrow DF 4.15 offset header exposing one register.
- Important symbols: `regNCSConfigurationRegister1` at `0x0901` with `_BASE_IDX` `4`.
- Dependencies/integration: requires the companion mask header to interpret fields; naming suggests access through a newer `reg*` convention rather than older `mm*`.
- Risks/study notes: the base index changed from older visible DF headers (`0`/`4` depending block), so callers must not blindly reuse accessor setup from another generation.
