# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-kms.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-kms.c`
- Purpose: top-level DRM/KMS device setup for the i.MX8MQ DCSS path.
- Important symbols/config: `dcss_kms_driver`, `dcss_drm_mode_config_funcs`, `dcss_mode_config_helpers`; `dcss_kms_bridge_connector_init()` creates one encoder plus a bridge-backed connector.
- Dependencies: DRM GEM DMA helpers, fbdev DMA helpers, bridge/connector discovery via `drm_of_find_panel_or_bridge()`, and DCSS-specific `dcss_crtc_init()/deinit()`.
- Integration role: `dcss_kms_attach()` allocates the DRM device, initializes mode config/vblank/bridge/CRTC, registers the device, and starts the generic DRM client; `detach` and `shutdown` unwind or quiesce atomic state.
- Risks: no panel-only fallback if `drm_of_find_panel_or_bridge()` returns only a panel and no bridge; cleanup paths are explicit and must stay aligned with future init changes.
- Study note: this file is orchestration only; actual modeset/plane semantics live in the DCSS CRTC/plane helpers.
