# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn35/dcn35_opp.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn35/dcn35_opp.c`
- Purpose: thin DCN3.5 OPP layer that reuses DCN20 construction, adds FGCG control, and extends register-state dumping with ABM state.
- Important symbols: `dcn35_opp_construct`, `dcn35_opp_set_fgcg`, `dcn35_opp_read_reg_state`; local `REG`/`FN` macros reinterpret the DCN20 base pointers as DCN35 register layouts.
- Dependencies: built on `dcn20_opp` object model and `reg_helper.h`.
- Integration role: demonstrates a minimal generation bump where behavior is mostly inherited and only new registers/features are surfaced.
- Risks: heavy use of casts means the DCN35 register structs must stay layout-compatible with the DCN20 base expectations. Only read-state and clock-gating changes are visible here, so other DCN35 differences must live elsewhere.
- Study notes: useful example of AMD’s “extend by register table + a few helpers” approach.
