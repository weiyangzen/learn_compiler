# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.h

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.h`
- Purpose: public calculation surface for the DCN4 DML2 core. It exposes mode-support, mode-programming, watermark/ARB/register extraction, support-info extraction, FAMS2 programming, DPTE row-height, cursor DLG, and enum-to-string helpers.
- Important symbols: `dml2_core_calcs_mode_support_ex`, `dml2_core_calcs_mode_programming_ex`, `dml2_core_calcs_get_*` accessors, `dml2_core_calcs_get_stream_fams2_programming`, `dml2_core_calcs_get_global_fams2_programming`.
- Dependencies: leans on `dml2_core_shared_types.h` for the large internal state types and forward-declares many register/programming structs, so this header is an API boundary rather than an implementation detail dump.
- Integration role: callers appear to run support/programming once, then read back derived register blocks and informative/support metadata from the populated `mode_lib`.
- Risks/study notes: the API is heavily in/out pointer based and index based (`pipe_index`, `plane_index`), so correctness depends on stable plane/pipe mapping. The typoed type name `display_configuation_with_meta` is visible in the API and is therefore ABI-relevant inside this subtree.
