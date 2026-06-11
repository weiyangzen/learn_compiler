# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.h

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_hwseq.h`
- Purpose: public/private prototype surface for the DCN3.2 sequencer implementation.
- Important symbols/configuration: exports the notable control points from the `.c` file, including idle optimizations, SubVP locking, MALL/DSC/ODM management, bandwidth prep, topology checks, blanking, and link disable.
- Dependencies/integration: includes `hw_sequencer_private.h`, so these declarations feed both the global `hwss` vtable and the lower-level `hwseq->funcs` table set up elsewhere.
- Risks/study notes: header exposes one prototype not shown in the implementation here, `dcn32_cab_for_ss_control()`, so its definition must exist outside this subset or this is drift to verify.
