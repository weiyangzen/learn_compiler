## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

Partial view of a generated libabigail ABI XML fixture. This chunk describes the “new” ABI side for Android common-mainline kernel DRM objects, using `<abi-instr>` blocks keyed by original source paths, `LANG_C89`, and `address-size='64'`.

Purpose: it records ABI-relevant declarations for diff/suppression testing, not executable logic. The visible data includes struct/union layouts, pointer and qualified type aliases, function pointer signatures, global function declarations, and one exported variable. It is intended to be consumed by libabigail test tooling as structured ABI input.

Important visible symbols and structures:

- `drm_crtc_helper.c`: exported helpers such as `drm_helper_encoder_in_use`, `drm_helper_crtc_in_use`, `drm_crtc_helper_set_mode`, `drm_crtc_helper_set_config`, `drm_helper_connector_dpms`, `drm_helper_force_disable_all`.
- DRM vtables/layouts: `drm_encoder_funcs`, `drm_encoder_helper_funcs`, and preceding `drm_bridge_funcs` members such as `mode_fixup`, `disable`, `post_disable`, `atomic_pre_enable`, `atomic_enable`, `atomic_disable`.
- `drm_dp_helper.c`: DP AUX and DPCD-facing ABI, including `drm_dp_aux`, `drm_dp_aux_msg`, `drm_dp_aux_cec`, `drm_dp_link`, `drm_dp_desc`, and exported functions like `drm_dp_dpcd_read`, `drm_dp_dpcd_write`, `drm_dp_link_probe`, `drm_dp_aux_register`, `drm_dp_read_desc`, DSC sink helpers.
- `drm_dsc.c`: Display Stream Compression ABI types `drm_dsc_config`, `drm_dsc_picture_parameter_set`, `drm_dsc_rc_range_parameters`, plus `drm_dsc_dp_pps_header_init`, `drm_dsc_pps_payload_pack`, `drm_dsc_compute_rc_parameters`.
- `drm_probe_helper.c`: connector polling/probing exports including `drm_kms_helper_poll_enable`, `drm_helper_probe_detect`, `drm_helper_probe_single_connector_modes`, `drm_kms_helper_hotplug_event`, `drm_helper_hpd_irq_event`.
- `drm_plane_helper.c`: exported `drm_primary_helper_funcs` variable and `drm_primary_helper_destroy`.
- `drm_dp_mst_topology.c`: extensive MST topology ABI: `drm_dp_mst_topology_mgr`, `drm_dp_mst_port`, `drm_dp_mst_branch`, sideband message structs/unions, payload/VCPI structs, EDID structs, and exported MST lifecycle/allocation helpers.
- `drm_atomic_helper.c`: beginning of atomic helper ABI, including `dma_fence_ops`, writeback structs, and exported atomic check/commit/wait helpers.

Dependencies are represented by `type-id-*` references rather than source includes. The ABI graph depends heavily on earlier and later XML definitions outside this chunk: many parameter and member types are only resolvable by following `type-id` links elsewhere in the same file. Absolute source paths under `/ws/android/kernel/aosp/common-mainline/common/...` document provenance but are fixture metadata.

Integration role: this fixture gives libabigail a serialized ABI corpus for comparing kernel DRM API/ABI changes. The `elf-symbol-id` attributes identify exported ABI symbols; `size-in-bits` and `layout-offset-in-bits` encode layout-sensitive data that diff tools can compare or suppress.

Risks: manual edits are brittle because changing one `type-id`, offset, size, or declaration can invalidate cross-references or alter expected diff behavior. The chunk is partial, so the matching “old” ABI, suppression rules, root XML metadata, and closing declarations are not visible. Do not infer actual kernel behavior from this alone; it records declarations and layout, not implementation bodies.

Study notes: read each `<abi-instr path=...>` as one compilation-unit ABI snapshot. For ABI questions, prioritize exported `<function-decl>` and `<var-decl>` entries, then follow their parameter/member `type-id`s into struct, pointer, qualified, array, union, and function-type definitions. Offsets are in bits, so 64-bit increments usually indicate pointer-sized fields on this target.
