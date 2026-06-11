## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a generated libabigail ABI XML fixture, not hand-written implementation code. It records a 64-bit C89 ABI view of an Android common-mainline kernel build, grouped by `<abi-instr>` source path. The file is the “new” side of a diff-suppression test, so its role is to provide concrete exported symbols, type layouts, enum values, and ELF symbol IDs for comparison.

Important visible ABI areas:

- DRM helpers: `drm_of_*`, `drm_debugfs_create_files`, `drm_debugfs_remove_files`, `drm_crtc_add_crc_entry`, `drm_get_panel_orientation_quirk`.
- MIPI DSI ABI: structs `mipi_dsi_device`, `mipi_dsi_host`, `mipi_dsi_host_ops`, `mipi_dsi_msg`, `mipi_dsi_packet`, `mipi_dsi_driver`; enums `mipi_dsi_pixel_format`, `mipi_dsi_dcs_tear_mode`; exported functions for host/device registration, packet creation, generic/DCS read/write, sleep/display/brightness control, and driver registration.
- TTM memory/BO ABI: structs `ttm_mem_global`, `ttm_bo_global`, `ttm_mem_zone`, `ttm_operation_ctx`, `ttm_tt`, `ttm_bo_device`, `ttm_bo_driver`, `ttm_buffer_object`, `ttm_mem_reg`, `ttm_mem_type_manager`, `ttm_dma_tt`; many exported buffer-object, memory, mapping, swapout, and page allocation functions.
- Linux component framework: internal structs `component_match_array`, `component`, `master`; public `component_ops`; exported `component_match_add_*`, `component_master_*`, `component_bind_all`, `component_add*`, `component_del`.
- Driver core/bus ABI: device lifecycle, sysfs attribute helpers, device links, child/device matching, root/class device creation, logging helpers, bus iteration/registration, subsystem interface registration, deferred probe helpers from `dd.c`.
- The chunk ends inside `drivers/base/syscore.c` while defining `syscore_ops`, so that section is incomplete.

Dependencies are encoded through `type-id` references rather than C includes. The XML links declarations back to kernel paths such as `include/drm/drm_mipi_dsi.h`, `include/drm/ttm/*`, `include/linux/device.h`, `include/linux/component.h`, `drivers/base/base.h`, and implementation files under `drivers/gpu/drm`, `drivers/gpu/drm/ttm`, and `drivers/base`.

Integration role: libabigail will parse this fixture to reconstruct ABI graphs. Fields like `size-in-bits`, `layout-offset-in-bits`, `visibility`, `binding`, `elf-symbol-id`, enum values, function parameter order, and return `type-id`s are the meaningful test data. The repeated `filepath`, `line`, and `column` attributes help tie ABI nodes to original source locations.

Risks/study notes:

- Type IDs are local to this XML graph and should be treated as references, not stable semantic names.
- Struct layout offsets and sizes are ABI-sensitive; small kernel header changes can produce large fixture diffs.
- Several structs are implementation-private but still present in the ABI corpus because they are reachable from exported symbols or debug info.
- Function signatures expose pointer ownership and callback surfaces only structurally; behavior must not be inferred from this XML alone.
- Because this is a partial chunk, earlier/later type definitions and the final `syscore.c` contents may affect full-file interpretation.
