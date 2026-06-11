# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.h`
- Purpose: declaration header for DCN3.6 register initialization.
- Important symbols/configuration: exports `dmub_srv_dcn36_regs_init()` and inherits the full DCN35 interface.
- Dependencies/integration/risk/study notes: minimal file; correctness is entirely downstream of the shared DCN35 backend and the generated 3.6 register headers.
