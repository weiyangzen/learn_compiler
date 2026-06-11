# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/Kconfig

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/Kconfig`
Purpose: main Kconfig for OMAP2+ framebuffer support.

Important symbols/configuration: `FB_OMAP2` depends on `FB`, `GPIOLIB`, and `DRM_OMAP = n`; selects `FB_OMAP2_DSS`, optional `OMAP2_VRFB`, and `FB_IOMEM_HELPERS`; `FB_OMAP2_DEBUG_SUPPORT` toggles debug output; `FB_OMAP2_NUM_FBS` controls number of framebuffers; includes `dss/Kconfig` and `displays/Kconfig`.

Dependencies/integration role: configures the newer DSS-based fbdev stack rather than the OMAP1 custom controller stack.

Risks: mutual exclusion with DRM OMAP is explicit; framebuffer count range may exceed actual overlay availability on some systems if misconfigured.

Study notes: this is the root of the newer architecture: DSS core plus display drivers.
