# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_vidi.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_vidi.c`
- Purpose: virtual Exynos display backend (“VIDI”) that exposes a fake connector/CRTC/planes and generates synthetic vblank via a timer.
- Important symbols/config: `vidi_context` aggregates encoder, connector, CRTC, three planes, connection state, optional EDID, and a 50 Hz timer; `fake_edid_info` is used when userspace has not injected EDID; `vidi_connection_ioctl()` toggles connection and optionally imports EDID from userspace.
- DRM integration: `vidi_bind()` creates three planes through `exynos_plane_init()`, creates an Exynos CRTC of type `EXYNOS_DISPLAY_TYPE_VIDI`, then a virtual connector and simple TMDS encoder; vblank is faked by `vidi_fake_vblank_timer()`.
- Dependencies: local Exynos CRTC/plane helpers, DRM EDID/probe/vblank helpers, framebuffer DMA helper, component framework, and sysfs attribute `connection`.
- Risks/study notes: encoder helper callbacks are stubs, and `vidi_update_plane()` only logs DMA address rather than programming hardware, so this is a test/virtual path rather than a real scanout backend; `vidi_connector_destroy()` is empty, so cleanup depends on broader DRM/component lifetime handling; connection/EDID state is mutex-protected but hotplug is software-driven.
