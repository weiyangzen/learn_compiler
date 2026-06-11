## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial XML ABI corpus used by libabigail tests, likely as input data for ABI diff/suppression behavior. This chunk records Linux DRM-related ABI declarations, layouts, type IDs, pointer/qualified type aliases, exported variable symbols, and exported function symbols.

**Important symbols/configuration:** The visible ABI units are `<abi-instr>` entries for DRM source paths, all `address-size='64'` and `language='LANG_C89'`. Major visible areas include:
- `drivers/gpu/drm/drm_crtc_helper.c`: CRTC/encoder/plane helper structs and exported helpers such as `drm_crtc_helper_set_mode`, `drm_crtc_helper_set_config`, `drm_helper_force_disable_all`.
- `drivers/gpu/drm/drm_dp_helper.c`: DisplayPort AUX/link/DSC helpers, including `drm_dp_aux`, `drm_dp_aux_msg`, `drm_dp_link`, `drm_dp_desc`, and exported `drm_dp_dpcd_read`, `drm_dp_link_probe`, `drm_dp_aux_register`, `drm_dp_read_desc`.
- `drivers/gpu/drm/drm_dsc.c`: DSC config and packed PPS ABI, including `drm_dsc_config`, `drm_dsc_picture_parameter_set`, `drm_dsc_compute_rc_parameters`.
- `drivers/gpu/drm/drm_probe_helper.c`: hotplug and connector probing exports.
- `drivers/gpu/drm/drm_plane_helper.c`: exported `drm_primary_helper_funcs` variable and `drm_primary_helper_destroy`.
- `drivers/gpu/drm/drm_dp_mst_topology.c`: MST topology manager, port, branch, sideband message, payload, EDID structures, and many MST exported helpers.
- The next unit begins `drivers/gpu/drm/drm_atomic_helper.c`, showing writeback and DMA fence related ABI structures before truncation.

**Dependencies and type graph:** This XML is highly cross-referenced by `type-id-*` identifiers rather than inline C syntax. Structs reference DRM, Linux kernel, DisplayPort, EDID, framebuffer, mutex, workqueue, list, fence, and atomic-state types. ABI identity depends on exact layout data such as `size-in-bits`, `layout-offset-in-bits`, enum values, pointer widths, const-qualified pointer aliases, and function parameter/return type IDs.

**Integration role:** The file is test fixture data, not executable code. It lets libabigail compare ABI declarations against another ABI corpus and verify whether expected differences are reported or suppressed. Exported ABI surface is represented through `function-decl`, `var-decl`, and `elf-symbol-id` attributes.

**Risks:** Because this is generated XML, small edits to offsets, sizes, IDs, enum values, or symbol names can invalidate test expectations. The chunk begins and ends mid-document, so the full XML validity, enclosing corpus metadata, and later declarations are not visible. Type IDs are local to the corpus; studying a single chunk requires following references within the full file.

**Study notes:** Treat each `<abi-instr>` as an ABI snapshot for one compiled source path. For ABI-diff reasoning, prioritize exported `function-decl`/`var-decl` entries and public struct layouts. For suppression tests, changes in helper callback tables, DRM object state structs, DisplayPort MST structs, and packed protocol structs are especially relevant because they affect binary-visible layout or callable symbol signatures.
