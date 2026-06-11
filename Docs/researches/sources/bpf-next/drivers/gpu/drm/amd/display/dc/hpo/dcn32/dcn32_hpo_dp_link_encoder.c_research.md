# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.c`
- Purpose: thin DCN3.2 wrapper around the DCN3.1 HPO DP link encoder implementation.
- Important symbols: `dcn32_hpo_dp_link_enc_is_in_alt_mode` duplicates the alt-mode check; `dcn32_hpo_dp_link_encoder_funcs` mostly reuses DCN31 handlers; `hpo_dp_link_encoder32_construct` installs the DCN32 function table.
- Dependencies: includes both DCN31 and DCN32 headers plus `reg_helper.h`.
- Integration role: version-specific constructor/function-table selection without reimplementing common link logic.
- Risks/study notes: code duplication is very high; behavior differences are limited to the function-table identity in this subset.
