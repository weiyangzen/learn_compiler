# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.h`
- Purpose: small declaration header for the DCN3.1.4 specialization.
- Important symbols/configuration: exports `dmub_srv_dcn314_regs` and `dmub_dcn314_is_psrsu_supported()`, while inheriting all core API from `dmub_dcn31.h`.
- Dependencies/integration/risk/study notes: used by `dmub_srv.c` to select DCN314 register tables and PSR-SU probing. Minimal risk here; the real correctness depends on matching the `.c` table with the generic DCN31 layout.
