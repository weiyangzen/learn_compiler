# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn4_fams2.h`
- Purpose: public internal header for the DCN4/FAMS2 PMO backend.
- Important symbols: exports the stage APIs for initialization, mcache optimization, vmin, p-state support, stutter, and strategy expansion.
- Dependencies: only includes `dml2_internal_shared_types.h`; all ABI is through the shared PMO in/out structs defined there.
- Integration role: consumed by the PMO factory and any top-level code that needs direct access to the DCN4 FAMS2 backend.
- Risks/study notes: very thin header; most behavior is encoded in shared structs, so header stability depends more on `dml2_internal_shared_types.h` than on this file.
