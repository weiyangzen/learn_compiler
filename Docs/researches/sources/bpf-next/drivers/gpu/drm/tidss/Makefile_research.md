# Research: sources/bpf-next/drivers/gpu/drm/tidss/Makefile

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/Makefile`
- Purpose: object list for the `tidss` DRM driver.
- Important symbols/configuration: `tidss-y` aggregates `tidss_crtc.o`, `tidss_drv.o`, `tidss_encoder.o`, `tidss_kms.o`, `tidss_irq.o`, `tidss_plane.o`, `tidss_scale_coefs.o`, `tidss_dispc.o`, and `tidss_oldi.o`; `obj-$(CONFIG_DRM_TIDSS) += tidss.o`.
- Integration role: shows the driver is built as a composite object with separate CRTC/plane/encoder/KMS/IRQ/DISPC blocks.
- Risks/study notes: no conditional sub-object selection is present here, so optional hardware feature specialization likely happens inside code paths rather than build-time splits.
