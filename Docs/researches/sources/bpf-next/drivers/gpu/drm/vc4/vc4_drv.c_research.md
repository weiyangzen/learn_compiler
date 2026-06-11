# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_drv.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_drv.c`
- **Purpose:** Top-level VC4/VC5 DRM driver entrypoint: allocates the DRM device, selects generation-specific driver ops, binds all subcomponents, coordinates firmware handoff, and registers the DRM device.
- **Important symbols/config:** `vc4_drm_driver` exposes render/GEM/ioctl support for gen4; `vc5_drm_driver` is modeset/GEM-only. `vc4_match_add_drivers()` discovers component devices by platform driver. `component_drivers[]` encodes the required bind order.
- **Dependencies:** Linux component framework, DRM core/fbdev helpers, Raspberry Pi firmware interface, DMA configuration from OF, and all VC4 subdrivers (`hvs`, `hdmi`, `vec`, `dpi`, `dsi`, `txp`, `crtc`, `v3d`).
- **Integration role:** Central assembly point for the display/GPU stack. `vc4_drm_bind()` sets DMA masks, initializes GEM/BO cache for gen4, binds components, loads KMS, disables boot-time CRTCs, registers the device, and creates a client framebuffer.
- **Risks:** Generation split is critical: gen4 keeps V3D render ioctls and file-private state, newer gens do not. Bind order matters for TXP/HVS/HDMI interactions. Firmware shutdown is best effort and may leave warning-only failures.
- **Study notes:** Read this after `vc4_drv.h` to map objects, then trace `vc4_platform_drm_probe()` -> `vc4_drm_bind()` to understand when each subdriver becomes live.
