# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_link_encoder.h`
Purpose: DCN3.2 link-encoder public header. Important symbols: exposes construction, `enc32_hw_init`, DP-output enable, DP-alt query, and max-link-cap logic; unlike earlier headers it adds no major register-list macro here. Dependencies/integration: includes `dcn30_dio_link_encoder.h` and relies on inherited register definitions. Risks/study notes: the absence of new register macros emphasizes that DCN32’s visible delta is behavioral and capability-query logic, not a large public register-schema change.
