# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.h

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.h`
Purpose: exports the DCN3.0 register table and the two visible DCN3.0-specific window-loading functions. It depends on `dmub_dcn20.h`, so integration is explicitly additive rather than standalone. Study note: the small API surface matches the implementation; anything else for DCN3.0 is inherited or defined elsewhere.
