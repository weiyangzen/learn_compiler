# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_link_encoder.c`
Purpose: DCN4.01 link encoder combines DCN35-style BE enable semantics with DCN32-style DMUB alt-mode/max-link-cap logic and connector-speed BIOS capability discovery. Important symbols: `enc401_hw_init` keeps the standard AUX/TMDS init, `dcn401_link_encoder_setup` now enables both `DIG_BE_CLK_EN` and `DIG_BE_ENABLE`, `dcn401_is_dig_enabled` checks both bits, `dcn401_get_dig_mode` reads `DIG_BE_MODE`, and `dcn401_link_encoder_construct` sets USB-C from connector ID and imports DP2/UHBR capabilities. Dependencies/integration: uses DCN31 DIO mux helper, DCN32 alt-mode/max-link-cap helpers, and older DP/TMDS helper operations. Risks/study notes: `enable_dp_output` still becomes a no-op in BIOS-bypass mode, similar to DCN32; there is a duplicated local `MIN` guard in the visible file, which suggests low-level copy/paste churn rather than functional change.
