## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_drv.h`
- Shared Rockchip DRM glue header: defines output-mode constants, device limits (`ROCKCHIP_MAX_*`), `ROCKCHIP_OUTPUT_DSI_DUAL`, and the Rockchip-specific CRTC state extension `struct rockchip_crtc_state`.
- Key integration types are `struct rockchip_drm_private` for IOMMU/MM management, `struct rockchip_encoder` for encoder endpoint routing, and helper casts like `to_rockchip_crtc_state()` / `to_rockchip_encoder()`.
- Dependencies are core DRM, component, I2C, module, and IOMMU/device plumbing; this header is the contract joining VOP/VOP2/encoders to the DRM master. Risk/study note: many fields are hardware-policy state (`output_mode`, `bus_format`, `color_space`, AFBC flags) and are populated across encoder and CRTC atomic paths, so state flow matters.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_fb.c`
- Provides framebuffer creation and DRM mode-config initialization for the Rockchip driver; `rockchip_fb_create()` wraps GEM framebuffer init and optionally adds AFBC metadata with `drm_gem_fb_afbc_init()`.
- Important hooks are `rockchip_drm_fb_funcs`, `rockchip_mode_config_helpers`, and `rockchip_drm_mode_config_funcs`; `rockchip_drm_mode_config_init()` sets default bounds to `4096x4096`, installs atomic helpers, and enables normalized zpos.
- Depends on DRM framebuffer/GEM/atomic helper layers and the GEM object implementation. Risk/study note: AFBC handling is conditional on `modifier[0]`; max dimensions are generic defaults here, so later drivers like VOP2 may tighten mode-config limits.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_fb.h`
- Minimal public header exporting `rockchip_drm_mode_config_init(struct drm_device *dev)`.
- Acts as the narrow interface from display pipeline drivers into framebuffer/mode-config setup.
- Study note: no local types or policy live here; all behavior is in `rockchip_drm_fb.c`.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_gem.c`
- Implements Rockchip GEM memory management with two backends: IOMMU-backed page/SG mappings (`rockchip_gem_alloc_iommu()`) and direct DMA allocations (`rockchip_gem_alloc_dma()`), plus mmap, PRIME import/export, dumb buffers, and vmap/vunmap.
- Important symbols are `rockchip_gem_iommu_map/unmap`, `rockchip_gem_get_pages/put_pages`, `rockchip_gem_create_object`, `rockchip_gem_dumb_create`, `rockchip_gem_prime_get_sg_table`, and `rockchip_gem_prime_import_sg_table`; backend choice is driven by `drm->dev_private->domain`.
- Dependencies include DRM GEM/PRIME/DMA helpers, `drm_mm`, IOMMU, DMA-BUF, and the private MM lock from `rockchip_drm_private`. Risks/study notes: imported non-IOMMU buffers must map as one contiguous DMA range; `rockchip_drm_gem_object_mmap_iommu()` maps the whole page array regardless of `user_count`; `pages` presence is used as the backend discriminator during free/mmap.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_gem.h`
- Defines `struct rockchip_gem_object`, extending `drm_gem_object` with CPU mapping, DMA/IOMMU addresses, `drm_mm_node`, page array, SG table, and mapped size.
- Exposes the Rockchip GEM API surface for PRIME, allocation/free, and dumb-buffer creation; `to_rockchip_obj()` is the central cast helper.
- Integration role is cross-cutting: scanout code reads `dma_addr`, PRIME paths consume `sgt`, and mmap/vmap use `kvaddr`/`pages`. Study note: field semantics are backend-dependent, so readers must not assume both DMA and page-backed fields are valid.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop.c`
- Main VOP1 display controller driver: owns CRTC/plane atomic ops, register programming, scaling, AFBC enablement, gamma LUT updates, vblank/flip completion, IRQ handling, clock/reset/runtime-PM sequencing, and component bind/unbind.
- Core structures/macros are `struct vop`, `struct vop_win`, register access helpers (`VOP_*`, `vop_reg_set()`), format conversion helpers, `scl_vop_cal_scl_fac()`, plane/crtc helper tables, `rockchip_drm_wait_vact_end()`, and `vop_component_ops`; encoder state comes through `rockchip_crtc_state`.
- Depends on hardware-description tables from `rockchip_drm_vop.h`, GEM DMA addresses, RGB helper, and DRM atomic/vblank/self-refresh helpers. Risks/study notes: many hardware constraints are enforced late in atomic checks (YUV alignment, AFBC limits, one AFBC plane per CRTC); enable/disable paths rely on DSP-hold and line-flag interrupts with timeouts; win0 alpha blending has an explicit workaround; register writes are shadowed in `regsbak`, so cached state correctness is critical.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop.h`
- Hardware description header for VOP1: defines AFBC modifier policy, register descriptor structs (`vop_reg`, `vop_win_phy`, `vop_data`, etc.), interrupt/alpha/scaling enums, and inline scaling/load-balance helpers.
- Important configuration includes `ROCKCHIP_AFBC_MOD`, `VOP_FEATURE_OUTPUT_RGB10`, `VOP_FEATURE_INTERNAL_RGB`, interrupt bit layouts, alpha blend bitfield builders, and scaling helpers like `scl_get_scl_mode()` / `scl_vop_cal_lb_mode()`.
- Integration role is table-driven: SoC-specific data fill these structs, and `rockchip_drm_vop.c` interprets them generically. Risk/study note: comments document semantic mismatches that matter for ABI compatibility, especially AFBC modifier expectations and version-sensitive RGB/BGR swap behavior.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop2.c`
- Main VOP2 driver for newer SoCs: implements plane/crtc atomic logic, AFBC/rotation/scaling/CSC programming, gamma LUT handling, overlay/video-port setup, debugfs state/register dumps, IRQ handling, and component bind/unbind.
- Key pieces are format/modifier conversion helpers, AFBC transform math, `vop2_setup_scale()`, `vop2_setup_csc_mode()`, plane/crtc helper tables, debugfs dump helpers, `vop2_create_crtcs()`, `vop2_win_init()`, and bind-time regmap/clock/GRF setup; behavior is heavily gated by `vop2->version` and `vop2->data->ops`.
- Dependencies include `rockchip_drm_gem` DMA addresses, `rockchip_drm_vop2.h` register maps/ops/data, regmap/syscon/clk/PM, and DRM atomic/debugfs helpers. Risks/study notes: the code has multiple visible SoC-specific sharp edges, including AFBC-only windows on some parts, single-CRTC gamma LUT limits on RK3568, early-return paths in `vop2_enable()` that do not unwind clocks/PM/DMA attach, a suspicious YUV UV-plane address calculation using `fb->obj[0]`, and bind-time per-VP IRQ request failures that are logged but not fatal.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_vop2.h`
- Large register/metadata header for VOP2: declares SoC version IDs, feature bits, window/video-port metadata structs, register enums, register offsets/bitfields, and inline regmap accessors such as `vop2_win_write()` and `vop2_cfg_done()`.
- Important symbols are `struct vop2_win_data`, `struct vop2_video_port_data`, `struct vop2_data`, `struct vop2_ops`, the many `RK3568_*`/`RK3576_*`/`RK3588_*` register definitions, and window register enum `enum vop2_win_regs`.
- Integration role is the hardware ABI between common VOP2 logic and SoC tables. Risk/study note: comments explicitly call out write-mask differences across SoCs and register semantic drift, so reviewers should treat version checks as correctness boundaries, not just optimization branches.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_lvds.c`
- Implements the Rockchip LVDS output block as a DRM component/encoder/bridge wrapper, with separate RK3288 and PX30 probe/power/configuration paths and bridge/panel discovery via OF graph.
- Important symbols are `struct rockchip_lvds`, `struct rockchip_lvds_soc_data`, `rockchip_lvds_encoder_atomic_check()`, SoC-specific `*_poweron`, `*_grf_config`, `*_set_vop_source`, encoder helper tables, and `rockchip_lvds_bind()/unbind()`.
- Depends on GRF syscon/regmap, runtime PM, clocks/PHY/pinctrl, DRM bridge/panel/of helpers, and `rockchip_encoder`. Risks/study notes: atomic check always sets `output_type = DRM_MODE_CONNECTOR_LVDS` even for RGB mode; enable error paths unprepare the panel but do not clearly undo prior power-on/config side effects; bind logic derives output/format from DT strings and remote bridge/panel properties.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_lvds.h`
- Register and bitfield definitions for RK3288 LVDS registers and PX30 GRF programming, plus helper macros for split PLL divider fields and write-mask-style GRF updates.
- Important configuration includes LVDS format/output bits (`LVDS_*`), RK3288 register offsets, and PX30 `FIELD_PREP_WM16` helpers such as `PX30_LVDS_FORMAT()` and `PX30_LVDS_VOP_SEL()`.
- Integration role is low-level hardware programming support for `rockchip_lvds.c`. Study note: this file is mostly raw hardware encoding, so it is best read alongside the power/config functions that sequence the writes.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_rgb.c`
- Small helper for internal RGB-style outputs: discovers panel/bridge endpoints, creates a simple DRM encoder plus bridge connector, and maps connector bus format to Rockchip CRTC output mode in `rockchip_rgb_encoder_atomic_check()`.
- Important symbols are `struct rockchip_rgb`, `rockchip_rgb_init()`, `rockchip_rgb_fini()`, and `rockchip_rgb_encoder_helper_funcs`; endpoint filtering uses `rockchip_drm_endpoint_is_subdriver()` to skip subordinate pipeline nodes.
- Depends on DRM bridge/panel/of helpers and `rockchip_encoder`. Risks/study notes: the atomic check sets `output_type = DRM_MODE_CONNECTOR_LVDS`, so “RGB” here is modeled through LVDS-style connector typing; `rockchip_rgb_init()` returns `NULL` when no endpoint exists but `ERR_PTR()` on lookup/init failures, so callers must distinguish the two.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_rgb.h`
- Tiny config-gated public header for `rockchip_rgb_init()` / `rockchip_rgb_fini()`.
- When `CONFIG_ROCKCHIP_RGB` is disabled it provides stubbed inline no-op implementations, keeping VOP/VOP2 call sites simple.
- Integration role is optional feature wiring; study note: callers can always invoke the API without extra `#ifdef` logic.
