# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_drv.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_drv.c`
- Purpose: top-level platform DRM driver for tilcdc.
- Important symbols/config: selects format sets based on hardware revision and `"blue-and-red-wiring"` DT property; reads `max-bandwidth`, `max-width`, and `max-pixelclock`; sets FIFO threshold per SoC variant; registers cpufreq notifier on supported builds.
- Dependencies/integration: probes MMIO/clock/IRQ, initializes CRTC then encoder, installs IRQ wrapper delegating to `tilcdc_crtc_irq()`, starts KMS polling, and registers DRM/fbdev client setup with chosen default color depth.
- Risks/study notes: format exposure is DT-sensitive and partly compatibility-driven (`legacy_formats` fallback); mode checking is split across generic atomic and CRTC-specific validation; revision detection depends on reading `LCDC_PID_REG` under runtime PM.
