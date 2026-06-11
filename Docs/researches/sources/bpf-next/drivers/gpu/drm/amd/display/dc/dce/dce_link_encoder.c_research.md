# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.c

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.c`
- Purpose: main DCE link-encoder implementation for DP/HDMI/DVI/LVDS/analog bring-up, training-pattern programming, MST allocation, HPD, AUX init, and encoder capability validation.
- Important symbols: function tables `dce110_lnk_enc_funcs` / `_no_hpd` and DCE6 variants; helpers like `link_transmitter_control`, `configure_encoder`, `aux_initialize`, `dce110_link_encoder_dp_set_phy_pattern`, and `dce110_link_encoder_update_mst_stream_allocation_table`.
- Dependencies/integration: sits between `struct link_encoder` and VBIOS/hardware. It consumes `dc_bios` callbacks (`transmitter_control`, `encoder_control`, `get_encoder_cap_info`), register helpers (`REG_UPDATE`, `REG_SET`, `REG_GET`), GPIO/HPD helpers, and timing/link-setting structs from display core headers.
- Visible behavior: constructor chooses function table based on HPD register availability, derives preferred DIG engine from transmitter ID, and patches feature flags from BIOS capability info; runtime paths program DP test patterns, set lane voltage/pre-emphasis, validate stream timing against encoder capabilities, and switch DIG backend/frontend routing.
- Risks: `dce110_link_encoder_enable_hpd` and `dce110_link_encoder_disable_hpd` modify a local `value` but never write it back, so HPD enable/disable appears ineffective in this file. `enable_hpd` also reads `DC_HPD_EN` from `hpd_enable` instead of the register `value`, which looks wrong. MST allocation waits up to `DP_MST_UPDATE_MAX_RETRY` but reports no failure if the hardware never clears the update bits.
- Study notes: DCE6 support is mostly forked in small helper variants that omit newer registers (`DP_DPHY_SCRAM_CNTL`, etc.); reviewing the function tables is the fastest way to see generation-specific behavior.
