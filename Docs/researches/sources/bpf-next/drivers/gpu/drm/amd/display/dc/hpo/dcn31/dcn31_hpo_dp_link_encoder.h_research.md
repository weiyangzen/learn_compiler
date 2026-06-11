# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h`
- Purpose: declares the DCN3.1 HPO DP link encoder type, constructor, public entry points, and the register/mask/shift description macros.
- Important symbols: `DCN3_1_HPO_DP_LINK_ENC_REG_LIST`, `DCN3_1_HPO_DP_LINK_ENC_REGS`, `DCN3_1_HPO_DP_LINK_ENC_MASK_SH_LIST`, and `struct dcn31_hpo_dp_link_encoder`.
- Dependencies: includes `link_encoder.h`; uses DAL register-field helper macros like `SRI`, `SRII`, `SE_SF`.
- Integration role: ASIC-specific resource tables instantiate these macros to feed the generic DCN31 implementation.
- Risks/study notes: register lists include 4 SAT VC rows and 4 VC rate controls, matching the `.c` implementation’s fixed-size handling.
