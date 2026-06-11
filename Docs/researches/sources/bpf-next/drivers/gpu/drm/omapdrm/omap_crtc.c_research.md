# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_crtc.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_crtc.c`
Core CRTC implementation for OMAP DRM: mode validation, enable/disable sequencing, pending/vblank/framedone tracking, manual-update support, color management, and the DSS manager callbacks used by outputs. Important symbols are `omap_crtc_set_enabled()`, `omap_crtc_vblank_irq()`, `omap_crtc_framedone_irq()`, `omap_crtc_atomic_*` hooks, and custom `omap_crtc_state` shadowing rotation/zpos/manually-updated state. Depends on DISPC IRQ/control helpers, DRM atomic/vblank/color APIs, and `omapdss.h` manager callbacks; integration role is the KMS-side owner of each DSS manager/channel. Risks: enable/disable behavior differs for HDMI, digit outputs, and manual-update displays; event/pending state is concurrency-sensitive and mixes workqueues, wait queues, and IRQ paths.
