# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn35/dcn35_opp.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn35/dcn35_opp.h`
- Purpose: DCN3.5 OPP register/schema header for the small set of additions over DCN2.0.
- Important symbols: `OPP_REG_VARIABLE_LIST_DCN3_5`, `OPP_MASK_SH_LIST_DCN35`, `OPP_DCN35_REG_FIELD_LIST`; structs `dcn35_opp_registers`, `dcn35_opp_shift`, `dcn35_opp_mask`; prototypes for `dcn35_opp_construct`, `dcn35_opp_set_fgcg`, `dcn35_opp_read_reg_state`.
- Dependencies: includes `dcn20/dcn20_opp.h`.
- Integration role: adds `OPP_TOP_CLK_CONTROL`, `OPP_ABM_CONTROL`, and the `OPP_FGCG_REP_DIS` field required by the DCN35 overrides.
- Risks: the field-list macro wraps members inside an anonymous `struct`, unlike earlier flat field lists; callers must match that exact layout. Header guard is `__DCN35_OPP_H` without a trailing underscore, unlike neighboring files.
- Study notes: this header is intentionally small; the absence of broader changes suggests DCN35 OPP is mostly a DCN20-compatible block.
