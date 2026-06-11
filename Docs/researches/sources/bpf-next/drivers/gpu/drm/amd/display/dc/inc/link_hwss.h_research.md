# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_hwss.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_hwss.h`
- Purpose: function-pointer interface for per-link hardware sequencing.
- Important symbols: `link_hwss_ext` for DP/HPO-specific link operations and `link_hwss` for mandatory stream/audio setup/reset/output callbacks.
- Dependencies/integration: forward-declares `dc_link`, `link_resource`, `pipe_ctx`, `audio_output`; sits between generic link-service policy and hardware-specific encoder programming.
- Risks/study notes: comments distinguish optional vs mandatory callbacks, so missing implementations are an expected control path in some cases; sequencing mistakes here directly affect bring-up and teardown.
