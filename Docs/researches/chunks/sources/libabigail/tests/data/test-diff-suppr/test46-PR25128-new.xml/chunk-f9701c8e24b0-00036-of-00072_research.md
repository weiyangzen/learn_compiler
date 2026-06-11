## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is generated ABI XML data, not hand-written implementation. It records C type declarations, member layout, source file provenance, and type graph links for an Android common kernel DRM/I2C ABI snapshot. The filename indicates this is the “new” side of a libabigail diff/suppression regression fixture for PR25128.

Important visible symbols are mostly Linux kernel DRM structures and vtables: `drm_file`, `drm_minor`, `drm_display_mode`, `drm_vblank_crtc`, `drm_mode_config`, `drm_mode_config_funcs`, `drm_framebuffer`, `drm_atomic_state`, `drm_plane`, `drm_crtc`, `drm_connector`, `drm_connector_state`, `drm_crtc_state`, `drm_fb_helper`, and `drm_bridge`. It also includes I2C ABI types such as `i2c_adapter`, `i2c_algorithm`, `i2c_msg`, `i2c_lock_operations`, and `i2c_adapter_quirks`.

The XML uses ABIXML-style identifiers such as `type-id-7245` and `layout-offset-in-bits` to encode exact type relationships and binary layout. Many declarations reference types outside this chunk, so this fragment is only a partial graph. Source provenance is retained via `filepath`, `line`, and `column` attributes pointing into kernel headers like `include/drm/drm_connector.h`, `include/drm/drm_atomic.h`, `include/drm/drm_mode_config.h`, `include/linux/i2c.h`, and UAPI headers.

Integration-wise, this file is test data for libabigail’s ABI comparison tooling. The test likely loads this “new” corpus and compares it against a corresponding “old” XML plus suppression rules, checking whether specific type/member changes are reported or suppressed.

Risks and edge cases visible here include very large generated XML, brittle layout offsets, anonymous unions (`__anonymous_union__5`, `__anonymous_union__7`, `__anonymous_union__8`), bitfield-like boolean members with non-monotonic low-bit offsets, duplicated enum values such as `DRM_MODE_SUBCONNECTOR_Automatic` and `DRM_MODE_SUBCONNECTOR_Unknown`, and a visible typo-like type name `__drm_connnectors_state`. These are likely intentional reflections of debug info/source ABI and should not be normalized casually.

Study notes: read declarations as ABI facts, not semantic source code. `size-in-bits` and `layout-offset-in-bits` are the key compatibility data; `type-id-*` links define the graph; function-table structs such as `drm_crtc_funcs`, `drm_plane_funcs`, `drm_connector_funcs`, and helper vtables represent callback ABI surfaces.
