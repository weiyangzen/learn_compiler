# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.c`
- Purpose: top-level SH Mobile DRM platform driver with clock selection, IRQ handling, runtime/system PM, DRM device allocation, and KMS registration.
- Important symbols: `shmob_drm_setup_clocks()` maps logical clock sources to clock names and `LDDCKR` source bits; `shmob_drm_irq()` acknowledges LCDC interrupts and completes vblank/page flips; `shmob_drm_probe()` supports both DT match data and legacy platform data.
- Dependencies/configuration: uses GEM DMA/fbdev DMA helpers, runtime PM, LCDC register helpers, platform IRQs, and `shmob_drm_modeset_init()`.
- Integration role: root owner of the SH Mobile display device and the place where legacy platform data and DT configuration converge.
- Risks: interrupt enable and status bits share `LDINTR`, forcing spinlock-protected read-modify-write logic that is easy to break; the driver still has dual configuration paths, increasing maintenance surface.
- Study notes: probe flow is conventional, but clock-source handling explains later register programming in the CRTC code.
