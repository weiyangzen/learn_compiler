# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.h`
- Purpose: internal declaration header for Freescale DCU CRTC creation.
- Important symbols: `fsl_dcu_drm_crtc_create(struct fsl_dcu_drm_device *fsl_dev)`.
- Integration role: exposes the CRTC-construction entrypoint to the rest of the `fsl-dcu-drm` module.
- Study note: like the Exynos mini-headers, it is intentionally narrow; the actual CRTC contract is defined by the `.c` file and the device struct elsewhere.
