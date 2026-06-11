# Research: sources/bpf-next/include/drm/drm_crtc.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_crtc.h`
Defines the core CRTC ABI for KMS drivers: mutable `drm_crtc_state`, callback table `drm_crtc_funcs`, runtime object `drm_crtc`, legacy `drm_mode_set`, and object helpers/macros. Important symbols are the atomic state flags (`planes_changed`, `mode_changed`, `active_changed`, `connectors_changed`, `no_vblank`), color-management blobs (`degamma_lut`, `ctm`, `gamma_lut`), event/commit tracking, and driver hooks for reset, page flip, vblank, CRC, and atomic property/state operations. It depends on mode objects, planes, mode config, device, locks, and CRC/debugfs support, and sits at the center of display pipeline composition with encoders/connectors and atomic commit flow. Main risks are legacy-vs-atomic field confusion (`enabled`/`mode` on `drm_crtc` vs `enable`/`active`/`mode` in state), strict event/vblank lifetime rules, and the bitmask/index invariants (`drm_crtc_mask()`); study this header as the primary contract for modeset state ownership and commit sequencing.
