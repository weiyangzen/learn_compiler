# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_drv.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_drv.h`
Declares the Mali-DP driver’s shared state and per-plane/per-CRTC extensions to DRM atomic state. Core symbols are `struct malidp_drm`, `struct malidp_plane`, `struct malidp_plane_state`, `struct malidp_crtc_state`, config-valid constants, and the `MALIDP_ROTATED_MASK` helper. Integration role is to bridge generic DRM objects with hardware-specific validation/programming; study note: many later algorithms rely on these extra fields being kept in sync during duplicate/reset/destroy hooks.
