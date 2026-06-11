# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.h`
Header defines the AFMT register set, field metadata, AFMT vtable, base `afmt` type, and DCN30 container/constructor. Unlike many other headers here, it introduces a standalone mini-interface rather than only metadata for an existing generic block. Study note: optional power hooks in `struct afmt_funcs` explain why the C file checks for `afmt_poweron/afmt_powerdown` before touching memory-power state.
