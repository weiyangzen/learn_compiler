# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_enc_cfg.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_enc_cfg.h`
- Purpose: interface for dynamic assignment of DIG link encoder resources to links/streams.
- Important symbols: init/copy/assign/unassign/validate helpers, accessors for streams/links/encoders, availability checks, and transient-mode switch.
- Dependencies/integration: includes `core_types.h`; operates on `dc`, `dc_state`, `dc_stream_state`, `dc_link`, and `link_encoder` objects managed by the resource system.
- Risks/study notes: transient mode explicitly exposes old/new assignment overlap during commits, so callers must understand which state is authoritative; assignment validation is critical because runtime code depends on these mappings being coherent.
