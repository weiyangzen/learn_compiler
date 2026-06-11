## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial libabigail ABI XML corpus for a “new” side of a diff/suppression test. The visible chunk describes exported ABI from Android common-mainline DRM kernel objects, mostly `<abi-instr>` units for `drivers/gpu/drm/*.c` and related headers. It is generated ABI metadata, not handwritten kernel code.

**Important symbols/configuration:**
- XML uses `version='1.0'`, `address-size='64'`, `language='LANG_C89'`.
- Repeated `function-decl` entries expose global ELF symbols, source file/line, parameter `type-id`s, return `type-id`, visibility, binding, and `elf-symbol-id`.
- Major visible DRM helper APIs include:
  - Atomic helpers: `drm_atomic_helper_commit`, `*_swap_state`, `*_prepare_planes`, page flip, suspend/resume, cleanup.
  - DP/HDMI helpers: `drm_dp_dual_mode_*`, `drm_lspcon_*`, `drm_scdc_*`.
  - Simple KMS/GEM/framebuffer helpers: `drm_simple_display_pipe_*`, `drm_gem_fb_*`, `drm_fb_cma_*`.
  - Core DRM: `drm_open`, `drm_release`, `drm_ioctl`, `drm_dev_*`, `drm_master_*`, `drm_gem_*`, `drm_mm_*`, `drm_mode_*`.
- Important type/layout declarations visible:
  - `drm_simple_display_pipe`, `drm_simple_display_pipe_funcs`.
  - `drm_gem_object`, `drm_gem_object_funcs`.
  - `dma_buf`, `dma_buf_ops`, `dma_buf_attachment`, `dma_resv`, `dma_resv_list`.
  - `drm_atomic_helper_damage_iter`.
  - `drm_panel`, `drm_panel_funcs`.
  - `drm_master`, `drm_local_map`, `drm_dma_handle`, `drm_open_hash`, `drm_hash_item`, `drm_mm`, `drm_mm_node`, `drm_mm_scan`.
  - `drm_format_name_buf`, `cea_sad`.
- Enums visible include `drm_dp_dual_mode_type`, `drm_lspcon_mode`, `drm_ioctl_flags`, `drm_map_type`, `drm_map_flags`, `drm_mm_insert_mode`, and AGP `chipset_type`.

**Dependencies:** The ABI graph references many type IDs defined outside or earlier in the XML (`type-id-7186`, `type-id-7295`, etc.). Visible declarations depend on Linux/DRM headers such as `include/drm/drm_gem.h`, `drm_mm.h`, `drm_panel.h`, `drm_legacy.h`, `drm_ioctl.h`, `linux/dma-buf.h`, `linux/dma-resv.h`, and `linux/agp_backend.h`.

**Integration role:** This file acts as fixture input for libabigail ABI comparison. The chunk models exported DRM/kernel ABI with precise symbol signatures, struct sizes, member offsets, function pointer layouts, enum values, and source coordinates. It is especially relevant to tests that must detect or suppress ABI differences across large generated XML corpora.

**Risks/fragility:**
- The chunk starts and ends mid-file; some referenced type definitions and the closing XML context are unavailable here.
- Type IDs are globally cross-referenced and opaque; editing one entry manually can break references elsewhere.
- Layout-sensitive declarations use bit offsets and sizes. Small header changes can create broad diff noise.
- Some bitfield-like members have non-byte-aligned offsets, e.g. `allocated`/`scanned_block` in `drm_mm_node`; ABI tools must preserve these precisely.
- High enum constants such as `DRM_MM_INSERT_ONCE=2147483648` may stress signedness/underlying-type handling.
- Source file paths are absolute Android build paths, so this fixture is tied to generated debug info rather than local source layout.

**Study notes:** Read this as ABI data, not implementation. The useful units are exported ELF symbols, public struct layouts, enum values, and function pointer signatures. For test maintenance, avoid semantic edits unless regenerating the fixture; manual fixes should verify XML well-formedness and type-id consistency across the whole file.
