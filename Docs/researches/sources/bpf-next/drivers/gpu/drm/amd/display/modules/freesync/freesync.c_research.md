# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/freesync/freesync.c

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/freesync/freesync.c`
Purpose: FreeSync/VRR policy engine for refresh-range calculation, BTR/LFC handling, fixed-refresh/static-ramp behavior, flip-interval workaround, and VSIF/SDP packet generation.

Important symbols/configuration: `struct core_freesync` wrapper; refresh/duration conversion helpers; `mod_freesync_calc_v_total_from_refresh`; BTR and fixed-refresh policy (`apply_below_the_range`, `apply_fixed_refresh`, `update_v_total_for_static_ramp`); flip workaround detection; VSIF builders for v1/v2/v3 and DP SDP 1.3 repacking; public APIs `mod_freesync_create/destroy`, `mod_freesync_build_vrr_params`, `mod_freesync_handle_preflip`, `mod_freesync_handle_v_update`, `mod_freesync_build_vrr_infopacket`, `mod_freesync_calc_nominal_field_rate`, `mod_freesync_get_freesync_enabled`.

Dependencies/integration: depends on `dc_stream_state`, `mod_vrr_params`, `mod_freesync_config`, `dc_info_packet`, `signal_types` helpers, and DM timestamp services. It sits between stream timing/caps and hardware programming of VRR limits/infoframes.

Risks: lots of heuristic thresholds/hysteresis constants; arithmetic is integer-heavy and transport-specific (HDMI ceiling behavior differs intentionally); state mutations across preflip/vupdate depend on call ordering; infoframe packing is version-sensitive and hand-built. Some branches silently cap invalid panel ranges.

Study notes: this is policy, not low-level register code. The most important conceptual split is between range derivation (`build_vrr_params`), per-frame adaptation (`handle_preflip`/`handle_v_update`), and signaling (`build_vrr_infopacket`).
