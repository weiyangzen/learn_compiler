# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn321/dcn321_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn321/dcn321_dio_link_encoder.h`
Purpose: very small DCN3.21 link-encoder header. Important symbols: only exports `dcn321_link_encoder_construct` and inherits everything else from `dcn32_dio_link_encoder.h`. Dependencies/integration: this file signals that DCN321 is mostly a constructor/capability specialization, not a major new register model. Risks/study notes: because the header is so thin, behavioral differences must be hunted in the constructor/vtable wiring rather than in generation-specific macros.
