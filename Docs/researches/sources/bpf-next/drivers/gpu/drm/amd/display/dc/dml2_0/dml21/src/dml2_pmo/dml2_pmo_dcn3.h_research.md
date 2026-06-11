# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.h

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.h`
- Purpose: declarations for the DCN3 PMO backend.
- Important symbols: initialize, DCC/mcache optimization, Vmin init/test/optimize, and p-state-support init/test/optimize functions.
- Dependencies: `dml2_internal_shared_types.h`.
- Integration role: PMO factory/backend API.
- Risks/study notes: names suggest DCN3, but the logic is used in a broader DML2/DCN4 context via policy selection elsewhere.
