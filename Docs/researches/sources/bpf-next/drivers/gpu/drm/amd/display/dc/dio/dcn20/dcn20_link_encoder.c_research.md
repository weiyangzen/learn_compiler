# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.c`
- Purpose: DCN20 link encoder extension adding FEC control, USB-C alt-mode awareness, AUX golden-table init, and a non-VBIOS DP enable path scaffolded via PHY sequence config.
- Important symbols: `dcn2_mpll_cfg[]` encodes per-link-rate MPLL parameters. `enc2_fec_{set_enable,set_ready,is_active}()` manage FEC bits. `dcn20_link_encoder_enable_dp_output()` either defers to DCN10 or populates `phy_seq_cfg` when `avoid_vbios_exec_table` is set. `enc2_hw_init()` programs AUX DPHY registers from VBIOS golden table or fallback constants. `dcn20_link_encoder_is_in_alt_mode()` and `dcn20_link_encoder_get_max_link_cap()` adjust capabilities for USB-C DP2/DP4 mode.
- Dependencies/integration: Reuses most DCN10 behavior and types; extends the same `struct link_encoder_funcs` interface with FEC and alt-mode hooks.
- Risks/study notes: The no-VBIOS path appears incomplete in this file: it fills config and sets up the encoder but does not show full PHY programming here. The hardcoded MPLL tables and AUX fallback values are hardware-critical.
