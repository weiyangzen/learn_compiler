## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a large ABI XML test fixture for libabigail, representing exported ABI information from an Android/common-mainline Linux kernel DRM build. It is test data, not executable code. The visible content is mostly `<abi-instr>` blocks for DRM translation units, with exported function declarations, struct/union/enum layouts, pointer/qualified typedefs, and ELF symbol IDs.

Purpose: it records the “new” ABI side for a suppression/diff regression test, likely tied to PR25128 from the filename. The file lets libabigail compare ABI XML rather than compile source. The chunk focuses on DRM subsystem APIs: EDID helpers, encoder slave support, PRIME/dma-buf interop, rectangles, VMA offset management, flip work, modeset locking, atomic state, bridges, framebuffers, connectors, properties, planes, color management, printing, vblank, syncobjs, writeback, DRM client helpers, HDCP, compat ioctl, CMA GEM helpers, panels, and OF graph integration.

Important visible symbols and ABI surface include:

- DRM EDID helpers: `drm_do_get_edid`, `drm_get_edid`, `drm_edid_duplicate`, `drm_match_cea_mode`, HDMI infoframe helpers, SAD/speaker allocation extraction, monitor/audio detection.
- Encoder slave ABI: structs `drm_encoder_slave`, `drm_encoder_slave_funcs`, function pointer slots such as `set_config`, `destroy`, `dpms`, `mode_fixup`, `detect`, `get_modes`, plus exported wrappers like `drm_i2c_encoder_init`.
- PRIME/dma-buf interop: `dma_buf_export_info`, `drm_gem_dmabuf_export`, `drm_gem_prime_fd_to_handle`, `drm_gem_prime_handle_to_fd`, mmap/vmap/map/unmap helpers, SG/page conversion helpers.
- Modesetting core: `drm_atomic_*`, `drm_modeset_*`, `drm_bridge_*`, `drm_connector_*`, `drm_framebuffer_*`, `drm_plane_*`, `drm_property_*`.
- Synchronization/timing: `drm_vblank_*`, `drm_crtc_vblank_*`, `drm_syncobj_*`, `drm_timeout_abs_to_jiffies`.
- Memory/object helpers: `drm_vma_offset_*`, `drm_gem_cma_*`, `drm_mode_object_*`.
- Device tree/panel/bridge integration: `of_drm_find_bridge`, `of_drm_find_panel`, and partial `drm_of_*` declarations at the end of the chunk.

The XML encodes ABI-relevant details through `type-id` references rather than C names alone. Struct layout offsets and sizes are central: for example, `drm_encoder_slave` is 1088 bits with `base`, `slave_funcs`, `slave_priv`, and `bus_priv`; `drm_flip_work` is 704 bits with list heads and lock; `drm_syncobj` is 384 bits with refcount, fence, callback list, lock, and file. These are the facts libabigail will use to detect layout changes.

Dependencies are represented as referenced kernel header types and source paths, not imports. Visible headers include `include/drm/*`, `include/linux/i2c.h`, `include/linux/property.h`, `include/linux/dma-buf.h`, `include/linux/mm_types.h`, `include/linux/dma-fence-chain.h`, `include/linux/component.h`, and `include/linux/of_graph.h`. The XML depends on stable `type-id` cross-references within the larger file; many referenced IDs are defined outside this chunk.

Integration role: this fixture is consumed by libabigail’s ABI comparison tests. The exported `elf-symbol-id` attributes tie ABI declarations to symbol-table names, while paths and line numbers preserve origin metadata from the kernel build. The file is useful for testing suppression behavior across a broad, real-world C ABI surface.

Risks and caveats:

- This is a partial chunk; many `type-id` targets are not visible, so exact pointee types and full struct definitions cannot always be resolved here.
- Reordering, renumbering, or hand-editing `type-id` values can break internal XML consistency.
- ABI significance comes from layout, function signatures, symbol binding/visibility, and exported variable declarations such as `drm_gem_cma_vm_ops`; small edits may alter test expectations.
- The source paths are absolute build paths from `/ws/android/kernel/...`; they are fixture metadata and should not be treated as local repository paths.

Study notes: read this as a serialized ABI graph. Start with each `<abi-instr path=...>` as one compiled C source, then map exported functions to their parameter/return `type-id`s. For ABI-diff work, pay special attention to struct sizes, member offsets, anonymous unions, function pointer typedefs, variadic markers, const-qualified pointer chains, and `elf-symbol-id` stability.
