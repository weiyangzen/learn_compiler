# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_crtc.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_crtc.c`
Purpose: Meson CRTC implementation handling vblank control, atomic enable/disable/flush, and the large ISR-time register commit path for OSD1 and VD1. Important symbols: `struct meson_crtc`, variant helper tables for legacy vs G12A, IRQ-side `meson_crtc_irq()`, and enable helpers for OSD1/VD1/AFBC. Dependencies: Meson private state in `struct meson_drm`, VENC/VIU/VPP/register helpers, canvas API, and optional AFBC ops. Integration role: consumes staged state stored in `priv->viu` and pushes it into hardware on vblank; also owns DRM event delivery for pageflips. Risks/study notes: most hardware programming occurs in IRQ context from cached state rather than in atomic hooks; `vsync_forced` keeps interrupts alive for AFBC workflows; variant-specific register offsets (`MESON_G12A_VIU_OFFSET`) materially affect commit paths.
