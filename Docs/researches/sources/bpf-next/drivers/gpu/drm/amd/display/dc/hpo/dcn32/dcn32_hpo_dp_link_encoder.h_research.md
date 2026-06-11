# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.h`
- Purpose: exposes DCN3.2-specific mask/shift macro definitions and constructor prototype.
- Important symbols: `DCN3_2_HPO_DP_LINK_ENC_MASK_SH_LIST`; `hpo_dp_link_encoder32_construct`; `dcn32_hpo_dp_link_enc_is_in_alt_mode`.
- Dependencies: depends on DCN31 register/shift/mask structs even though it includes only `link_encoder.h` directly here.
- Integration role: hardware tables for DCN32 can differ at the macro level while still using the DCN31 struct layout.
- Risks/study notes: `dcn32_hpo_dp_link_enc_is_in_alt_mode` is declared twice; header guard comment says `DCN32` correctly, unlike the DCN42 header below.
