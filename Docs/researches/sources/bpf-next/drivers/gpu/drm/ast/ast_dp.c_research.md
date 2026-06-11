# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_dp.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_dp.c`
- Purpose: ASPEED embedded DisplayPort (`ASTDP`) output support: mode-index mapping, EDID reads via indexed registers, link/PHY control, and DRM encoder/connector objects.
- Important symbols: `ast_astdp_mode_index_table`, `ast_dp_launch()`, `ast_astdp_read_edid_block()`, `ast_dp_set_phy_sleep()`, `ast_dp_link_training()`, `ast_astdp_encoder_helper_atomic_*`, `ast_astdp_output_init()`.
- Dependencies/integration: depends on AST VBIOS mode state for refresh-rate indexing, on `modeset_lock` for serialized EDID access, and on AST indexed register helpers for MCU/DP controls.
- Risks: `ast_astdp_connector_helper_detect_ctx()` computes `status` correctly but returns `connector_status_connected` unconditionally in visible code, which looks like a likely bug. EDID support is limited to block 0; extension blocks are explicitly unsupported.
- Study notes: mode validation is table-driven by exact `hdisplay`/`vdisplay`, so refresh/flags are effectively ignored except for later mode-index adjustment.
